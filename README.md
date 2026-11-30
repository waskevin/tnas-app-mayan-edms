# Mayan EDMS for TerraMaster TOS

Mayan EDMS  是面向 TerraMaster TOS 的应用说明与部署文档。

## 应用简介

Mayan EDMS 是一套自托管文档管理系统，提供文档摄取、全文检索、元数据、工作流和权限管理；Web 服务由 Mayan 容器提供，数据依赖 PostgreSQL、Redis 和 RabbitMQ。

- 上游项目：https://www.mayan-edms.com
- Docker 镜像：`mayanedms/mayanedms:s4`
- 项目仓库：https://github.com/waskevin/tnas-app-mayan-edms

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 s4，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

```bash
docker run -d --name mayan-edms --restart unless-stopped -e TZ=Asia/Shanghai mayanedms/mayanedms:s4
```

Mayan EDMS 官方部署需要 PostgreSQL、Redis 和 RabbitMQ；本仓库 Compose 已按官方依赖关系补齐，Web 端口为容器 8000。数据目录均映射到 NAS 应用目录，不使用 host network 或 privileged。正式预检必须等待数据库迁移和 Web listener 均完成后，才接受运行证据。

## 配置与数据

- 配置项以官方镜像文档为准。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 Mayan EDMS 上游项目许可证为准。

## 相关链接

- 上游：https://www.mayan-edms.com
- 镜像：https://hub.docker.com/r/mayanedms/mayanedms


## 仓库文件

- README.md：项目说明与双架构部署说明。
- pp-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
