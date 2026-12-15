---
layout: post
date: 2026-12-15 14:41:53 +0800
title: "ARM 服务器部署 ERPNext：官方教程走不通怎么办"
slug: "1797316913"
categories: 软件应用
tags: [Web, 软件应用, Linux, ERP, ERPNext, Docker, ARM, Frappe, 自托管]
---
* content
{:toc}

ERPNext 官方文档推荐的 `easy-install.py` 一键部署在 x86 上很省事，但在 ARM64 服务器上，它要么因为镜像架构问题起不来，要么把建站过程藏在脚本里、出了问题不好排查。其实 `easy-install.py` 只是对 frappe_docker 仓库里 **Compose 模板 + overrides** 的一层包装——这层模板本身就是官方文档正式推荐的生产部署路线。
<!--more-->

我最后的做法是直接走这条手动模板路线，跳过 `easy-install.py`，并且修正了官方 ARM64 文档里一个多余的步骤（重建镜像）。本文记录完整过程。

> **一句话纠正官方 ARM64 文档：** 它让你先 `docker buildx bake --set "*.platform=linux/arm64"` 构建 arm64 镜像。**现在完全不需要**——Docker Hub 上的 `frappe/erpnext` 官方镜像已经发布了 `linux/arm64` 架构，你只要把 compose 模板里写死的 `platform: linux/amd64` **覆盖**成 `linux/arm64`，Docker 就会自动拉对的那个。

## 前置条件

- ARM64 服务器（AWS Graviton、Oracle Ampere、树莓派 4/5 等均可）
- Ubuntu 22.04/24.04，内存 ≥ 4GB
- 一个解析到服务器 IP 的域名（下文用 `erp.example.com` 代指）
- git

## 第一步：安装 Docker

用官方一键脚本，建议先审后跑：

```bash
curl -fsSL https://get.docker.com -o install-docker.sh
cat install-docker.sh           # 过一眼
sh install-docker.sh --dry-run  # 预演
sudo sh install-docker.sh       # 执行
```

验证：

```bash
docker --version
docker compose version
```

Docker 对 ARM64 的支持已经非常完善，这一步不会有问题。

## 第二步：克隆仓库并配置环境变量

frappe_docker 的"手动生产部署"全靠一个仓库 + 一组模板文件：

```bash
git clone https://github.com/frappe/frappe_docker
cd frappe_docker
```

仓库结构里和部署直接相关的就这几样：

```
frappe_docker/
├── compose.yaml          # 生产基础模板（frontend/backend/websocket/queue/scheduler…）
├── overrides/            # 按需叠加的功能片段
│   ├── compose.mariadb.yaml     # 加一个容器化 MariaDB
│   ├── compose.redis.yaml       # 加 redis-cache / redis-queue
│   ├── compose.noproxy.yaml     # 不挂反代，frontend 直接暴露 8080
│   └── compose.backup-cron.yaml # 加定时备份（ofelia）
├── example.env           # 环境变量样例
└── pwd.yml               # ⚠️ 一次性 demo，别上生产
```

复制环境变量文件（我用 `custom.env`，你也可以叫 `.env`，只是 `--env-file` 指到的文件名不同）：

```bash
cp example.env custom.env
nano custom.env
```

需要重点确认的几项（完整清单见仓库 `docs/02-setup/04-env-variables.md`）：

```bash
# 镜像：compose.yaml 里取 ${CUSTOM_IMAGE:-frappe/erpnext}:${CUSTOM_TAG:-$ERPNEXT_VERSION}
# 用官方镜像只要设 ERPNEXT_VERSION 即可锁定 tag
ERPNEXT_VERSION=v16
FRAPPE_BRANCH=version-16

# 本地已有镜像就直接复用，别每次 up 都去连 registry
PULL_POLICY=missing

# 容器化数据库的 root 密码（建站时 --db-root-password 也要用同一个值）
DB_PASSWORD=*** 换成你自己的强密码>

# 让 Gunicorn 信任反代传来的协议 / 真实 IP
FORWARDED_ALLOW_IPS=*
```

> 用 `compose.mariadb.yaml` + `compose.redis.yaml` 时，数据库、Redis 都在同一个 compose 网络里，`DB_HOST` / `DB_PORT` / `REDIS_CACHE` / `REDIS_QUEUE` 会用服务名做默认值，**不用手填**——只有改用外部数据库 / 外部 Redis 时才需要显式设置这几个。

## 第三步：注入 ARM 架构声明（关键）

**这才是 ARM 跑不通的根因：** 打开仓库的 `compose.yaml` 会看到，几乎每个 frappe 服务都写死了一行 `platform: linux/amd64`（configurator、backend、frontend、websocket、queue-short、queue-long、scheduler 都是）。在 ARM64 机器上强制拉 amd64，容器一起就报 `exec format error`。所以要做的就是把这一行**覆盖**成 `linux/arm64`。

**不要手动去逐个改 `compose.yaml` 和 overrides**——那样每次更新仓库都会被覆盖。新建一个专用的 override 文件，叠在最后、把 platform 改写成 arm64，最干净也方便纳入版本管理：

```bash
nano overrides/compose.arm64.yaml
```

```yaml
services:
  backend:
    platform: linux/arm64
  configurator:
    platform: linux/arm64
  frontend:
    platform: linux/arm64
  websocket:
    platform: linux/arm64
  queue-long:
    platform: linux/arm64
  queue-short:
    platform: linux/arm64
  scheduler:
    platform: linux/arm64
```

`mariadb` 和 `redis` 不加也行——它们的多架构 manifest 兼容性很好，Docker 会自动选对；要图省心也可以一并加上。

> **为什么只覆盖 `platform` 就够了、不用 `buildx` 重建镜像？**
> Docker Compose 按 `-f` 出现顺序叠加，后一个文件里同名字段会**覆盖**前一个。你这个 override 排在最后，就把基础模板里写死的 `linux/amd64` 改成了 `linux/arm64`。而 `frappe/erpnext` 在 Docker Hub 上本就是多架构镜像，`linux/arm64` 那一层现成存在，声明架构后 Docker 直接拉对的即可。官方 ARM64 文档里那句 `docker buildx bake --set "*.platform=linux/arm64"` 是镜像尚未提供 arm64 时的老办法，现在纯属多余。

## 第四步：渲染出最终 compose 文件

把基础模板和你需要的 override 用 `docker compose ... config` 合并渲染成一份完整、静态的 compose 文件。这份文件就是你以后生产环境的"事实来源"，建议存到一个单独目录里做版本管理：

```bash
mkdir -p ~/gitops

docker compose --env-file custom.env \
  -f compose.yaml \
  -f overrides/compose.mariadb.yaml \
  -f overrides/compose.redis.yaml \
  -f overrides/compose.noproxy.yaml \
  -f overrides/compose.backup-cron.yaml \
  -f overrides/compose.arm64.yaml \
  config > ~/gitops/compose.custom.yaml
```

### 这条命令里每个参数是什么意思

| 参数 | 作用 |
|------|------|
| `--env-file custom.env` | 指定变量文件。模板里的 `${ERPNEXT_VERSION}`、`${DB_PASSWORD}` 等占位符从这里取值。不加这个参数时 Compose 默认读当前目录的 `.env`，这里显式改用 `custom.env`。 |
| `-f compose.yaml` | **基础模板**，定义核心服务（configurator / backend / frontend / websocket / queue-* / scheduler）、`sites` 卷、镜像变量。**多个 `-f` 按书写顺序叠加，后面的同名字段覆盖前面的。** |
| `-f overrides/compose.mariadb.yaml` | 叠加一个容器化 **MariaDB**（`db` 服务），读取 `DB_PASSWORD`。基础模板本身不含数据库，靠这个 override 补上。 |
| `-f overrides/compose.redis.yaml` | 叠加 **redis-cache / redis-queue** 两个服务（缓存 + 任务队列）。 |
| `-f overrides/compose.noproxy.yaml` | **不挂反代**，让 `frontend` 直接把端口发布到宿主机 `:8080`（端口可用 `HTTP_PUBLISH_PORT` 改）。本教程先用它裸跑，反代在第七步再加。 |
| `-f overrides/compose.backup-cron.yaml` | 叠加一个 `ofelia` 的 **cron 容器**，按 `BACKUP_CRONSTRING`（默认 `@every 6h`）定时执行 `bench --site all backup`。备份落在 `sites` 卷里，记得拷离机器。 |
| `-f overrides/compose.arm64.yaml` | **你自己写的那个**，把基础模板写死的 `platform: linux/amd64` 覆盖成 `linux/arm64`。放在最后是为了让它覆盖前面所有文件。 |
| `config` | **只渲染、不部署**。把上面所有文件 + 变量合并、做 `${}` 插值、展开 YAML 锚点，输出规范化的最终 YAML 到标准输出。 |
| `> ~/gitops/compose.custom.yaml` | 把 `config` 的输出重定向存成一份独立文件，作为以后生产部署/排查的事实来源。 |

几个容易忽略的点：

- **`-f` 的顺序就是优先级**：越靠后越权威。把 `compose.arm64.yaml` 放最后，它的 `platform` 才会盖过 `compose.yaml` 里的 `linux/amd64`。
- **`config` 不联网、不建容器**：想先检查配置对不对、变量有没有取到，可以先只跑 `config` 看输出，确认无误再 `up`。
- **改了 `custom.env` 或 override 必须重新 `config`**：`compose.custom.yaml` 是渲染快照，不会自动跟着变。升级版本那节就是"重渲染 → 重启"。

渲染结果可以打开核对一下，每个 frappe 服务都应当带上 `platform: linux/arm64`：

```bash
grep -n platform ~/gitops/compose.custom.yaml
```

> 核对无误后，以后 `up` 只认这份 `compose.custom.yaml`。好处是部署内容是确定性的，不受仓库模板后续变更影响。

顺带一提：noproxy 模式下前端发布的端口由 `HTTP_PUBLISH_PORT` 控制（默认 8080）。宿主机 8080 被占用时，在 `custom.env` 里改成别的端口即可，反代配置里的 `proxy_pass` 记得同步。

## 第五步：启动容器

固定一个项目名（下文统一用 `-p frappe`，所有 `exec` 命令都要带上同一个 `-p`）。先显式拉镜像（ARM 上 `frappe/erpnext` 层较大，单独 pull 便于观察进度、失败可重跑）：

```bash
sudo docker compose -p frappe -f ~/gitops/compose.custom.yaml pull
```

再启动。带 `--force-recreate` 保证按新渲染的配置强制重建容器（改了 override 但不想留旧容器状态时尤其有用），`--remove-orphans` 清掉配置里已不存在的遗留服务：

```bash
sudo docker compose -p frappe -f ~/gitops/compose.custom.yaml up --force-recreate --remove-orphans -d
```

观察启动顺序：`db` 先变 healthy → `configurator` 跑完退出 → 其余服务才起。

```bash
docker compose -p frappe ps
```

ARM 上 MariaDB 初始化可能要 1-2 分钟。确认 `db` 是 `healthy`、`configurator` 已 `exited (0)` 之后，再进下一步建站。

## 第六步：创建站点

官方文档的建站命令本来就长这样（见 `docs/04-operations/01-site-operations.md`）：

```bash
docker compose -p frappe exec backend bench new-site \
  --mariadb-user-host-login-scope='172.%.%.%' \
  --db-root-password '<你的DB_PASSWORD>' \
  --admin-password '<想要的管理员密码>' \
  erp.example.com
```

- `--db-root-password` 填第二步 `custom.env` 里的 `DB_PASSWORD`。
- `--admin-password` 设 Administrator 密码，登录就用它。
- **`--mariadb-user-host-login-scope`**：官方文档里用的是 `%`（允许任意来源登录该站点数据库用户），我这里收紧成 `172.%.%.%`，只放行 Docker 桥接网段。容器里的 backend 连 `db` 时源 IP 正好落在这个网段，不给这个 scope 就会被 MariaDB 以 `Access denied` 拒绝。**这是 Frappe Docker 建站的标准参数，不是 ARM 专属偏方**——你在 `easy-install.py` 的自动建站里看不到它，只是因为脚本帮你加了。

如果你的 Docker 网络子网不是 `172.` 开头，先查一下再调整通配符，内网环境也可以直接用 `%`：

```bash
docker network inspect frappe_default | grep -i subnet
```

如果建站时没带 `--install-app`，单独补装 ERPNext：

```bash
docker compose -p frappe exec backend bench --site erp.example.com install-app erpnext
```

> ARM 上 `install-app` 需要 10-20 分钟（前端资源编译较慢），别中断，也别中途 Ctrl+C。

## 第七步：配置反向代理 + HTTPS

noproxy 让服务直接裸奔在 8080，生产需要在前面挂一个反向代理来做域名 + TLS。这里给三条路任选：

| 方案 | 适合场景 | 优点 | 代价 |
|------|----------|------|------|
| **内置 nginx-proxy override（推荐）** | 就用 frappe_docker 仓库，不想自己写反代配置 | 改 `-f` 文件名即可，acme 自动签/续证书，零手写 nginx 配置 | 多一个 nginx-proxy + acme 容器 |
| **宿主机 Nginx** | 机器上已有/想装宿主机 Nginx，要最大控制 | 简单直接、certbot 一键 | Nginx 装在宿主机，端口归宿主机管 |
| **自定义 Docker Nginx 容器** | 想完全自定义反代容器 | 不污染宿主机 | 需手写 nginx 配置 + 自己管证书续期 |

### 方案 A：用仓库自带的 nginx-proxy override（内置，最省事）

frappe_docker 的 `overrides/` 目录里本来就有现成的 nginx 反代方案，**根本不用自己写任何 nginx 配置**。原理是用 [nginx-proxy](https://github.com/nginx-proxy/nginx-proxy) 自动反代 + [acme-companion](https://github.com/nginx-proxy/acme-companion) 自动签发/续期 Let's Encrypt 证书。

做法：把第四步渲染命令里的 `compose.noproxy.yaml` **换成** 这两个 override：

```bash
docker compose --env-file custom.env \
  -f compose.yaml \
  -f overrides/compose.mariadb.yaml \
  -f overrides/compose.redis.yaml \
  -f overrides/compose.nginxproxy.yaml \
  -f overrides/compose.nginxproxy-ssl.yaml \
  -f overrides/compose.backup-cron.yaml \
  -f overrides/compose.arm64.yaml \
  config > ~/gitops/compose.custom.yaml
```

并在 `custom.env` 里加上两项：

```bash
NGINX_PROXY_HOSTS=erp.example.com      # 反代要接管的主机名
LETSENCRYPT_EMAIL=you@example.com      # 证书注册邮箱
```

重新渲染并 `up -d` 即可。nginx-proxy 监听 80/443、自动把请求转给 frappe 的 `frontend`，acme-companion 用 HTTP-01 自动签证书并续期。

> 经核对仓库自带 override：它们拉起的是 `nginxproxy/nginx-proxy:1.11.9-alpine` 与 `nginxproxy/acme-companion:2.8.3` 两个服务，且 `NGINX_PROXY_HOSTS` 会自动注入到 `frontend` 的 `VIRTUAL_HOST` / `LETSENCRYPT_HOST` 以及 `VIRTUAL_PORT`，并把 `TRUST_UPSTREAM_FORWARDED_PROTO` 置为 `on`——所以你确实只要设上面那**两项 env**，无需手写任何 nginx 配置。

> 前提：域名解析到本机、且 **80 端口能从公网访问**（HTTP-01 校验必需）。80/443 的防火墙放行在第八步统一配置、不要暴露 8080。**证书持久化见下一小节，这块最容易踩坑，别跳过。**

> 仓库里还有等价的 Traefik 方案：把上面两个 override 换成 `compose.proxy.yaml`（HTTP）或 `compose.https.yaml`（HTTPS，需设 `SITES_RULE` + `LETSENCRYPT_EMAIL`）。原理一样，都是"渲染时换 override 文件"，二选一即可。

#### 方案 A 的证书持久化（重要，别漏）

**为什么必须重视：** Let's Encrypt 对"同一组域名的重复签发"有速率限制（每个域名注册**每周最多 5 次**）。nginx-proxy / acme-companion 把签好的证书存在容器内的卷里——如果这个卷被删，acme 会重新走一遍签发；一旦反复重建容器把额度触顶，就会直接签发失败、站点长时间回不到 HTTPS。ACME 账号私钥也存在卷里，丢了会新建账号。所以证书相关卷**必须持久化**。

acme-companion 的标准卷路径（镜像固定，frappe override 沿用同一套）：

| 容器内路径 | 存什么 | 谁读 / 谁写 |
|-----------|--------|------------|
| `/etc/nginx/certs` | 证书与私钥 | acme 写、nginx-proxy 读（自带 override 里两边按同一命名卷挂，等价共享） |
| `/usr/share/nginx/html` | HTTP-01 挑战文件 | acme 写、nginx 读 |
| `/etc/nginx/vhost.d` | 每个域名的 vhost 片段 | 共享 |
| `/etc/acme.sh` | ACME 账号密钥 + 签发状态 | 仅 acme 用，**最关键** |

frappe 自带 override 默认用**命名卷**：`docker compose up` / 普通 `down`（不带 `-v`）会自动保留，但 `down -v` 和 `docker volume prune` 会清掉——这俩就是证书丢失的头号元凶。

**第一步：先看清到底生成了哪些卷**（卷名前缀 = `-p` 指定的项目名，本教程是 `frappe`）：

```bash
# 从渲染文件里找 proxy / acme 两个服务各自的挂载点
grep -nE 'nginx-proxy|acme|certs|html|vhost|acme.sh' ~/gitops/compose.custom.yaml

# 看实际存在的卷
docker volume ls | grep frappe
```

记下证书卷名。frappe 自带 override 用的是固定命名卷，加 `-p frappe` 后实际就叫 `frappe_nginx-proxy-certs`、`frappe_nginx-proxy-html`、`frappe_nginx-proxy-vhost`、`frappe_acme-data`。

**做法一（推荐）：保留命名卷 + 定期备份。** 不改动 override，只把卷纳入备份，并且**永远不要对生产 stack 用 `down -v`**。备份一个命名卷的内容：

```bash
# 把证书卷打包到宿主机当前目录（卷名替换成上一步查到的真实名字）
docker run --rm \
  -v frappe_nginx-proxy-certs:/from:ro \
  -v "$PWD:/to" \
  alpine tar czf /to/frappe-certs-$(date +%F).tar.gz -C /from .
```

把这个命令放进 crontab，配合你已有的 `~/gitops` 备份一起留存即可。

**做法二：把证书卷显式改挂到宿主机目录（bind mount），更直观、好备份。** 新建一个持久化 override，叠在 `compose.nginxproxy-ssl.yaml` 之后：

```bash
nano overrides/compose.nginxproxy-persist.yaml
```

```yaml
services:
  # 服务名与镜像已由 frappe 自带 override 确认：nginx-proxy、acme-companion
  nginx-proxy:
    volumes:
      - /home/ubuntu/frappe-proxy/certs:/etc/nginx/certs:ro
      - /home/ubuntu/frappe-proxy/html:/usr/share/nginx/html
      - /home/ubuntu/frappe-proxy/vhost.d:/etc/nginx/vhost.d
      - /var/run/docker.sock:/tmp/docker.sock:ro
  acme-companion:
    volumes:
      - /home/ubuntu/frappe-proxy/certs:/etc/nginx/certs
      - /home/ubuntu/frappe-proxy/html:/usr/share/nginx/html
      - /home/ubuntu/frappe-proxy/vhost.d:/etc/nginx/vhost.d
      - /home/ubuntu/frappe-proxy/acme.sh:/etc/acme.sh
      - /var/run/docker.sock:/var/run/docker.sock:ro
```

> 这里重新列出整段 `volumes`，是为了用 bind 目标覆盖自带 override 的命名卷（compose 按"容器内目标路径"合并卷，同目标后者覆盖前者）。docker.sock 沿用自带 override 的只读挂载，无需改动。

先在宿主机建好目录并放开权限（nginx-proxy 镜像里 nginx 以 root 读、acme 以 root 写，属主设 root 即可）：

```bash
sudo mkdir -p /home/ubuntu/frappe-proxy/{certs,html,vhost.d,acme.sh}
sudo chmod 755 /home/ubuntu/frappe-proxy/{certs,html,vhost.d,acme.sh}
```

然后把它加进渲染命令，**排在 `compose.nginxproxy-ssl.yaml` 之后**（`-f` 越靠后越权威，才能覆盖默认的命名卷）：

```bash
docker compose --env-file custom.env \
  -f compose.yaml \
  -f overrides/compose.mariadb.yaml \
  -f overrides/compose.redis.yaml \
  -f overrides/compose.nginxproxy.yaml \
  -f overrides/compose.nginxproxy-ssl.yaml \
  -f overrides/compose.nginxproxy-persist.yaml \
  -f overrides/compose.backup-cron.yaml \
  -f overrides/compose.arm64.yaml \
  config > ~/gitops/compose.custom.yaml
```

这样证书就落在 `/home/ubuntu/frappe-proxy/certs/`，直接 `rsync`/`tar` 这个目录就能备份，重建容器也不丢。

> **两条安全红线：**
> 1. `docker.sock` 一律**只读**挂载（`:ro`）——它让容器能自动发现其它容器的标签，但绝不要写成可读写。挂载 docker.sock 意味着该容器拥有读取全机 Docker 元数据的能力，反代容器要当作受信组件管理。
> 2. 首次签发**强烈建议先用 staging 端点**测通，避免把生产额度浪费在调试上：给 acme 容器加环境变量 `LETSENCRYPT_TEST=true`（走 Let's Encrypt staging），确认证书流程正常后再改回生产端点、删掉旧证书重签一次。

#### 若走 Traefik（compose.https.yaml）的证书持久化

如果你没选 nginx-proxy 而是选了上面提到的 Traefik 替代方案（`compose.https.yaml`），证书持久化的思路一样，但**存放形式不同**——值得单列一节。

经核对仓库自带 override，Traefik 方案拉起的是单个 `proxy` 服务（镜像 `traefik:v3.8`），用 ACME HTTP-01（走 `web`/80 入口）自动签发。它的证书不像 nginx-proxy 那样"一域名一目录"，而是**全部塞进一个文件**：`acme.storage=/letsencrypt/acme.json`，挂在命名卷 `cert-data` 上，加 `-p frappe` 后实际卷名是 `frappe_cert-data`。

两点 Traefik 特有的注意：

- **`compose.proxy.yaml` 是纯 HTTP**，里面根本没有 `cert-data` 卷，也就不涉及证书持久化；只有换成 `compose.https.yaml`（自动签发 + 80→443 跳转）才有证书要保。
- **`acme.json` 权限必须 600**，否则 Traefik 会直接拒绝启动并告警。改挂 bind 目录时要预先建好文件并 `chmod 600`。

所需 env（HTTPS 方案）：

```bash
SITES_RULE=Host(`erp.example.com`)   # Traefik 路由规则，多站点用 Host(`a.x`) || Host(`b.x`)
LETSENCRYPT_EMAIL=you@example.com
```

**做法一：保留命名卷 + 备份 `acme.json`。**

```bash
# 导出 acme.json（恢复后记得重新 chmod 600）
docker run --rm \
  -v frappe_cert-data:/from:ro \
  -v "$PWD:/to" \
  alpine cp /from/acme.json /to/traefik-acme-$(date +%F).json
```

**做法二：把证书目录改挂到宿主机（bind mount）。** 新建 override，叠在 `compose.https.yaml` 之后：

```bash
nano overrides/compose.https-persist.yaml
```

```yaml
services:
  proxy:
    volumes:
      - /home/ubuntu/frappe-traefik:/letsencrypt
      - /var/run/docker.sock:/var/run/docker.sock:ro
```

先建目录、预置 `acme.json` 并设权限（这是 Traefik 与 nginx-proxy 最大的不同）：

```bash
sudo mkdir -p /home/ubuntu/frappe-traefik
sudo touch /home/ubuntu/frappe-traefik/acme.json
sudo chmod 600 /home/ubuntu/frappe-traefik/acme.json
```

再把它加进渲染命令、**排在 `compose.https.yaml` 之后**（同目标 `/letsencrypt` 的 bind 会覆盖默认的命名卷）：

```bash
docker compose --env-file custom.env \
  -f compose.yaml \
  -f overrides/compose.mariadb.yaml \
  -f overrides/compose.redis.yaml \
  -f overrides/compose.https.yaml \
  -f overrides/compose.https-persist.yaml \
  -f overrides/compose.backup-cron.yaml \
  -f overrides/compose.arm64.yaml \
  config > ~/gitops/compose.custom.yaml
```

这样证书就落在 `/home/ubuntu/frappe-traefik/acme.json`，直接备份这个文件即可。

> Traefik 的 staging 试签方式也和 nginx-proxy 不同：不是环境变量，而是给 `proxy` 追加一条 command——`--certificatesResolvers.main-resolver.acme.caServer=https://acme-staging-v02.api.letsencrypt.org/directory`。同样建议先用 staging 跑通、删掉 `acme.json` 再切生产端点正式签一次。安全红线（docker.sock 只读、生产 stack 禁用 `down -v`/`volume prune`）与方案 A 完全一致。

### 方案 B：宿主机 Nginx

```bash
sudo apt install nginx
```

新建 `/etc/nginx/sites-available/erp`。**注意 http 级必须带 `map $http_upgrade $connection_upgrade`**（放在 `/etc/nginx/nginx.conf` 的 `http {}` 里，或本文件顶部）——socket.io 同时承载 WebSocket 升级和 HTTP 长轮询，**绝不能把 `Connection` 硬编码成 `"upgrade"`**，否则长轮询会被上游当成畸形握手：

> **`http2` 写法随 nginx 版本不同：** 下面用的 `listen 443 ssl http2;` 是 Ubuntu 24.04 apt 源（nginx 1.24）的写法；若你从 nginx.org 官方仓库装（≥1.25.1），`listen ... http2` 已废弃，要拆成 `listen 443 ssl;` + `http2 on;` 两行。下文 Cloudflare 变体用的就是新写法。

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}
```

然后写站点：

```nginx
server {
    listen 80;
    server_name erp.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name erp.example.com;

    ssl_certificate     /etc/letsencrypt/live/erp.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/erp.example.com/privkey.pem;

    # 主应用
    location / {
        client_max_body_size 50m;
        proxy_pass            http://127.0.0.1:8080;
        proxy_http_version    1.1;
        proxy_connect_timeout 10s;
        proxy_read_timeout    120s;

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        # 【关键】若这里只放行 HTTP、不给 Connection 升级，
        # frappe 的 socket.io 也能走下面的独立 location。
    }

    # 实时通道：socket.io 独立 location
    location ^~ /socket.io {
        proxy_pass            http://127.0.0.1:8080;
        proxy_http_version    1.1;
        proxy_set_header      Upgrade     $http_upgrade;
        proxy_set_header      Connection  $connection_upgrade;   # ← 走 map，别写死

        proxy_buffering off;                                     # 长轮询响应不能被缓冲
        proxy_cache     off;
        proxy_connect_timeout 10s;
        proxy_send_timeout    300s;
        proxy_read_timeout    300s;                              # 远大于 Engine.IO pingInterval

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        client_max_body_size    1m;
        client_body_buffer_size 8k;
    }
}
```

启用并签发证书：

```bash
sudo ln -s /etc/nginx/sites-available/erp /etc/nginx/sites-enabled/erp
sudo nginx -t && sudo systemctl reload nginx

sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d erp.example.com
```

> ERPNext 容器里的 `frontend` 已配好 `UPSTREAM_REAL_IP_*` 和 `TRUST_UPSTREAM_FORWARDED_PROTO`，宿主机 Nginx 只要按上面透传 `X-Forwarded-For` / `X-Forwarded-Proto`，真实客户端 IP 和协议就能正确还原。

#### 变体：前置 Cloudflare + 回源认证（AOP）

如果你的域名挂在 Cloudflare，推荐这条：**Cloudflare 边缘处理浏览器侧 TLS，回源只接受持有 CF 客户端证书的请求**——源站 IP 就算泄露，公网也进不来。核心三步：

1. 在 Cloudflare 后台申请 **Origin CA 证书**（一张 15 年有效、只被 CF 信任的证书），部署到源站 `/etc/nginx/cert/`；同时下载 `authenticated_origin_pull_ca.pem`。
2. Cloudflare SSL/TLS 模式设为 **Full (strict)**，并开启 **Authenticated Origin Pulls**。
3. 源站 nginx 443 配置改成下面这样（只贴关键差异，`map $http_upgrade` 和 location 结构同方案 B）：

```nginx
server {
    listen 443 ssl;
    http2 on;
    server_name erp.example.com;

    ssl_certificate     /etc/nginx/cert/cert.pem;          # CF Origin CA 签发的证书
    ssl_certificate_key /etc/nginx/cert/privkey.pem;

    # 【关键】回源认证：只允许 Cloudflare 携带客户端证书连接
    ssl_client_certificate /etc/nginx/cert/authenticated_origin_pull_ca.pem;
    ssl_verify_client      on;
    ssl_verify_depth       1;

    ssl_protocols             TLSv1.2 TLSv1.3;
    ssl_ciphers               ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305;
    ssl_prefer_server_ciphers off;
    ssl_session_cache         shared:SSL:10m;
    ssl_session_timeout       5m;
    ssl_session_tickets       off;

    location / {
        client_max_body_size 50m;
        proxy_pass           http://127.0.0.1:8080;
        proxy_http_version   1.1;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $http_cf_connecting_ip;   # 真实访客 IP 从 CF-Connecting-IP 拿
        proxy_set_header X-Forwarded-For   $http_cf_connecting_ip;
        proxy_set_header X-Forwarded-Proto $scheme;

        # TLS 1.3 下 CF 客户端证书是"请求阶段"才校验，加这行堵漏
        if ($ssl_client_verify != SUCCESS) { return 444; }
    }

    location ^~ /socket.io {
        proxy_pass           http://127.0.0.1:8080;
        proxy_http_version   1.1;
        proxy_set_header     Upgrade    $http_upgrade;
        proxy_set_header     Connection $connection_upgrade;
        proxy_buffering off;
        proxy_cache     off;
        proxy_read_timeout  300s;
        proxy_send_timeout  300s;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $http_cf_connecting_ip;
        proxy_set_header X-Forwarded-For   $http_cf_connecting_ip;
        proxy_set_header X-Forwarded-Proto $scheme;
        if ($ssl_client_verify != SUCCESS) { return 444; }
    }
}
```

要点：

- **不需要 certbot**。CF Origin CA 15 年一张，续期在 Cloudflare 后台点一下。
- **`$http_cf_connecting_ip`** 是 Cloudflare 每个请求带上的真实访客 IP；**不要**用 `$proxy_add_x_forwarded_for` 拼客户端送的原始 XFF，那个可被伪造。
- **`ssl_verify_client on` 是"源站只服务 Cloudflare"** 的核心。TLS 1.2 下没证书直接握手失败；TLS 1.3 下用 `if ($ssl_client_verify != SUCCESS)` 兜住请求阶段的窗口。
- **`listen 80` 建议直接不写**（或写个 `default_server return 444;` 兜底），强制所有回源走 443。防火墙也只需要放行 443（Cloudflare 只用 443 回源 Full/strict）。
- HSTS 由 Cloudflare 边缘下发即可，源站不必再叠。

### 方案 C：自定义 Docker Nginx 容器

需要完全自己掌控反代配置时才用这条；多数情况选方案 A 就够了。

前提：让 ERPNext 的 `frontend` 不再对外暴露 8080（渲染前把 `custom.env` / override 里的端口去掉，或只绑 `127.0.0.1`），改由同网络的 nginx 容器转发。

新建 `~/gitops/proxy-compose.yml`：

```yaml
name: frappe
services:
  proxy:
    image: nginx:alpine          # 官方镜像已含 arm64
    platform: linux/arm64
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./nginx/certbot/conf:/etc/letsencrypt:ro
      - ./nginx/certbot/www:/var/www/certbot:ro
    networks:
      - frappe_default           # 加入 ERPNext 所在网络

networks:
  frappe_default:
    external: true
```

`./nginx/conf.d/erp.conf` 内容与方案 B（宿主机 Nginx）基本一致，只是 `proxy_pass` 直接指向容器服务名：

```nginx
    location / {
        proxy_pass http://frontend:8080;
        # 其余 header / websocket 配置同方案 B
    }
```

证书用 certbot webroot 方式签（宿主机不常驻 Nginx）：

```bash
docker run --rm \
  -v "$(pwd)/nginx/certbot/conf:/etc/letsencrypt" \
  -v "$(pwd)/nginx/certbot/www:/var/www/certbot" \
  certbot/certbot certonly --webroot \
  -w /var/www/certbot -d erp.example.com
```

启动反代：

```bash
docker compose -p frappe -f ~/gitops/proxy-compose.yml up -d
```

之后把 `certbot renew` 放进 crontab 定时续期。

> 方案 A 已经用仓库自带的 override 解决了"容器化反代 + 自动签证书"，本方案 C 只在你需要**完全自定义** nginx 配置（特殊 location、自定义头、非常规证书流程）时才手写。

### 反代常见错误速查

| 症状 | 根因 | 修正 |
|------|------|------|
| 实时通知（右上角铃铛、消息推送）不刷新 | socket.io 长轮询请求被 `Connection: "upgrade"` 硬编码打成畸形握手 | http 级加 `map $http_upgrade $connection_upgrade`；`/socket.io` location 里 `Connection` 用 `$connection_upgrade` |
| 长轮询频繁断、日志出现 `upstream timed out` | `proxy_read_timeout` 太小 | socket.io 单独一个 location，`proxy_send/read_timeout 300s`，`proxy_buffering off` |
| 通知/重置密码邮件里的链接是 `http://` | 反代没传 `X-Forwarded-Proto` | 每个 location 加 `proxy_set_header X-Forwarded-Proto $scheme;`；backend 侧 `FORWARDED_ALLOW_IPS=*` |
| 用户 sid cookie 没有 Secure 标记 | 同上，proto 没透传导致 frappe 视为 http | 同上 |
| 登录后跳登录页、循环 | `Host` 头和 `FRAPPE_SITE_NAME_HEADER` 对不上 | 单站点：`proxy_set_header Host erp.example.com;` 与站点名保持一致；多站点：写 `$host` |
| Cloudflare 前面挂源站，`$remote_addr` 全是 CF IP | 没用真实访客 IP | `proxy_set_header X-Real-IP $http_cf_connecting_ip;` 或用 `realip` 模块 + `set_real_ip_from` CF 段 |
| 直接扫源站 IP 就能访问，AOP 白配了 | 只在 `location /` 检查了 `ssl_client_verify` | 每个 location 都加 `if ($ssl_client_verify != SUCCESS) { return 444; }`；或干脆在 server 级 `return 444`；防火墙只放 443 |
| 上传附件报 `413 Request Entity Too Large` | 反代和容器 `CLIENT_MAX_BODY_SIZE` 不一致 | 反代 `client_max_body_size` 与容器 env `CLIENT_MAX_BODY_SIZE` 对齐 |

## 第八步：配置防火墙

反代已经就位，现在收紧防火墙。方案 B（宿主机 Nginx）装好 nginx 包后，ufw 就有 `Nginx Full` 这个应用配置档（80+443），直接用：

```bash
sudo apt install ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx Full'
sudo ufw enable
```

> 如果你选的是方案 A（容器化 nginx-proxy）或 Traefik override——宿主机并没有装 nginx 包，`Nginx Full` 档不存在，改用按端口放行，效果一样：
>
> ```bash
> sudo ufw allow 80/tcp
> sudo ufw allow 443/tcp
> ```

noproxy 裸跑阶段如需临时从外网直连 8080 调试，才加 `sudo ufw allow 8080/tcp`，**调完记得 `sudo ufw delete allow 8080/tcp`**。生产环境由反代接管 80/443，不对外暴露 8080。

> 走 Cloudflare + AOP 变体的话，源站其实只需要 443（CF 回源 Full/strict 不走 80），可以再收紧成 `sudo ufw delete allow 'Nginx Full' && sudo ufw allow 443/tcp`。

## 验证

浏览器打开 `https://erp.example.com`，看到 ERPNext 登录页即成功。

- 账号：`Administrator`
- 密码：第六步 `--admin-password` 设的值

登录后走完初始化向导（语言、时区、公司名、货币），再建一个日常使用的用户账号。

## 渲染出的 compose 文件长什么样

`~/gitops/compose.custom.yaml` 的核心片段（变量已全部解析、锚点已展开）：

```yaml
name: frappe
services:
  backend:
    image: frappe/erpnext:v16
    platform: linux/arm64
    pull_policy: missing
    restart: unless-stopped
    environment:
      FORWARDED_ALLOW_IPS: "*"
      GUNICORN_WORKERS: "2"
      GUNICORN_THREADS: "4"
    volumes:
      - type: volume
        source: sites
        target: /home/frappe/frappe-bench/sites
    depends_on:
      configurator:
        condition: service_completed_successfully

  db:
    image: mariadb:11.8
    restart: unless-stopped
    command:
      - --character-set-server=utf8mb4
      - --collation-server=utf8mb4_unicode_ci
      - --skip-character-set-client-handshake
    environment:
      MYSQL_ROOT_PASSWORD: <你的DB_PASSWORD>
    volumes:
      - type: volume
        source: db-data
        target: /var/lib/mysql
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 5s
      timeout: 5s
      retries: 5

  frontend:
    image: frappe/erpnext:v16
    platform: linux/arm64
    pull_policy: missing
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      BACKEND: backend:8000
      FRAPPE_SITE_NAME_HEADER: $$host
      NGINX_LISTEN_PORT: "8080"
      # ...

  # configurator / queue-long / queue-short / scheduler / websocket 均已带 platform: linux/arm64

volumes:
  db-data:
  redis-queue-data:
  sites:
```

## 日常运维

```bash
# 查看状态 / 日志
docker compose -p frappe ps
docker compose -p frappe logs --tail=100 backend

# 系统健康检查 / 手动备份
docker compose -p frappe exec backend bench --site erp.example.com doctor
docker compose -p frappe exec backend bench --site erp.example.com backup --with-files

# 安全重启（不删卷、不丢数据）
docker compose -p frappe -f ~/gitops/compose.custom.yaml restart
```

### 升级 ERPNext

改了 `custom.env` 里的镜像 tag 后，**重新渲染 → 拉取 → 重启 → migrate**（下面以 noproxy 的 override 列表为例；若你已切到 nginx-proxy 或 Traefik，用第七步对应那条渲染命令，别忘了把持久化 override 也带上）：

```bash
nano custom.env   # 比如把 ERPNEXT_VERSION=v16 改成 v16.1.0

docker compose --env-file custom.env \
  -f compose.yaml \
  -f overrides/compose.mariadb.yaml \
  -f overrides/compose.redis.yaml \
  -f overrides/compose.noproxy.yaml \
  -f overrides/compose.backup-cron.yaml \
  -f overrides/compose.arm64.yaml \
  config > ~/gitops/compose.custom.yaml

sudo docker compose -p frappe -f ~/gitops/compose.custom.yaml pull
sudo docker compose -p frappe -f ~/gitops/compose.custom.yaml up -d
docker compose -p frappe exec backend bench --site all migrate
```

> 备份建议：`~/gitops/` 和 `custom.env` 放进一个私有 git 仓库，部署配置全程可追溯、可回滚。

### 更新 frappe_docker 仓库

你的 `custom.env` 和自建的 override 都放在克隆目录里，日后 `git pull` 更新模板时怎么不弄丢它们，分两种情况：

- **全是新增文件**（`custom.env`、`overrides/compose.arm64.yaml` 都是仓库里没有的文件名）：`git pull` 不会碰 untracked 文件，直接拉即可，无需任何操作。
- **改过仓库自带文件**（比如你直接动过 `overrides/` 里原有文件或 `compose.yaml`）：先暂存再拉取再恢复——

```bash
git stash        # 本地改动进暂存区
git pull         # 拉上游模板更新
git stash pop    # 恢复本地改动（冲突就手动合并一下）
```

这也正是我坚持"定制全部放独立 override 文件、不动模板本体"的原因：更新永远是干净的。拉完新模板后记得**重新 `config` 渲染**（新模板可能改了服务定义），再走一遍上面的升级流程。

### 彻底重来（会删数据，谨慎）

部署搞砸了、想从零再跑一遍时用这套。`down -v` 会**连卷一起删**——数据库、sites、证书卷全部没了：

```bash
sudo docker compose -p frappe -f ~/gitops/compose.custom.yaml down -v
sudo docker volume prune -a    # 再清掉散落的无名/残留卷
```

> ⚠️ 只适用于**还没有生产数据**的阶段（比如首次部署反复试错）。已有正式数据想重来：先 `bench backup --with-files` 并把 `sites` 卷里的备份拷离机器，再执行上面的清理。这也是证书持久化一节反复强调"生产 stack 别手滑 `down -v`"的原因。

## 关于 easy-install.py（可选捷径）

`easy-install.py deploy` 做的事，本质上就是：克隆仓库 → 用同一套 compose 模板渲染出 compose 文件 → 帮你启动 → 跑一次 `bench new-site`（自动带上 `--mariadb-user-host-login-scope`）。在 x86 上它能一条龙跑完；在 ARM 上常常卡在架构解析、自动建站上。

既然渲染、启动、建站这几步我们都自己手动做了，而且做得更可控，`easy-install.py` 就没有非用不可的理由了。图省事可以留着它生成初稿，但**生产部署请以你手动渲染、纳入版本管理的那份 `compose.custom.yaml` 为准**，不要拿 `pwd.yml`（一次性 demo）上生产。

## 踩坑总结

| 症状 | 原因 | 解决 |
|------|------|------|
| 容器报 `exec format error` | Docker 把 frappe/erpnext 解析成 amd64 | 加 `overrides/compose.arm64.yaml`，给所有 frappe 服务声明 `platform: linux/arm64`（**不用 buildx 重建镜像**） |
| 手动 `bench new-site` 报 `Access denied` | 没带 `--mariadb-user-host-login-scope` | 加上该参数（官方文档默认 `%`，可收紧成 `172.%.%.%`） |
| backend 反复重启 | `db` 还没 healthy / `configurator` 还没退出就被依赖 | 等 `db`=healthy、`configurator`=exited(0) 再操作 |
| install-app 非常慢 | ARM 上 esbuild 编译前端资源性能低于 x86 | 耐心等，内存 ≥ 4GB，别中途 Ctrl+C |
| 改了模板没生效 | 直接编辑了 `compose.yaml`，下次更新被覆盖 | 用独立 override + `config` 渲染，模板与定制分离 |

## 参考资料

- [frappe_docker 官方仓库](https://github.com/frappe/frappe_docker)
- [Setup Examples（手动模板部署）](https://github.com/frappe/frappe_docker/blob/main/docs/02-setup/06-setup-examples.md)
- [Site Operations（new-site 命令）](https://github.com/frappe/frappe_docker/blob/main/docs/04-operations/01-site-operations.md)
- [官方 ARM64 说明](https://github.com/frappe/frappe_docker/blob/main/docs/01-getting-started/03-arm64.md)
- [ERPNext Docker 镜像（多架构）](https://hub.docker.com/r/frappe/erpnext/tags)
