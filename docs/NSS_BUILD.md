# ImmortalWrt NSS 构建说明

本仓库默认分支 `master` 用于日常开发和修改，当前基于官方 ImmortalWrt 最新
`openwrt-25.12` 分支，叠加社区 NSS（Qualcomm Network Subsystem）补丁栈与
`jdcloud_re-ss-01`（京东云亚瑟 AX1800 Pro，IPQ6000/IPQ6018）设备支持，并使用
GitHub Actions 手动构建固件。

## 分支构成

`master` 分支 = 官方 `immortalwrt/immortalwrt` 的 `openwrt-25.12` 最新提交
（当前记录为 `8801380b`）+ 来自
[laipeng668/immortalwrt](https://github.com/laipeng668/immortalwrt)
`openwrt-25.12` 分支的 NSS 提交 + 本仓库添加的构建配置、CI 工作流和文档。

NSS 补丁栈整合了 qosmio 与 JiaY-shi 的 IPQ 系列 NSS 支持代码，NSS 用户态
驱动与 NSS 固件来自
[laipeng668/nss-packages](https://github.com/laipeng668/nss-packages)
（qosmio/nss-packages 的衍生分支）。

- 默认配置使用 `CONFIG_TESTING_KERNEL=y`，即内核 6.18（分支内为 6.18.68）；
  如需 6.12 内核，删除该选项后重新构建即可。
- 目标设备为 `qualcommax/ipq60xx` 的 `jdcloud_re-ss-01`，使用 512MB 内存
  profile（`CONFIG_ATH11K_MEM_PROFILE_512M=y`）。1GB 魔改机请勿直接使用本
  配置，需要另做内存配置。
- 默认包含 `kmod-tun`，供 Tailscale 等需要 `/dev/net/tun` 的服务使用。
- NSS 固件版本为 12.5；若需要 WDS/MESH 等依赖 NSS FW 11.4 的功能，请修改
  配置中的 `CONFIG_NSS_FIRMWARE_VERSION_12_5=y`。

## GitHub Actions 构建

工作流文件：`.github/workflows/build-jdcloud-re-ss-01.yml`

触发方式：仅支持手动触发。在 GitHub 仓库页面进入
**Actions → Build NSS firmware (JDCloud RE-SS-01) → Run workflow**，选择
`master` 分支并运行。推送代码不会自动触发构建。

构建流程会克隆本仓库 `master` 分支、更新 feeds、应用
`configs/jdcloud_re-ss-01.config`、检查 NSS 相关配置已启用，然后下载并编译
固件。工作流会缓存 `ccache`（编译缓存）和 `staging_dir`（host 工具与交叉
工具链）：首次冷构建通常需要 1–2 小时，后续构建在缓存命中时可跳过工具链
编译并复用未变化的编译产物，耗时通常明显缩短（具体取决于配置和源码改动）。
工作流超时设为 6 小时。

构建产物会发布到 Releases 页面的 `latest` 标签（固定 tag，每次构建覆盖旧
产物，只保留最新一次构建的文件），下载地址为
`https://github.com/weihuoya/immortalwrt/releases/tag/latest`。发布内容包括：

- `immortalwrt-qualcommax-ipq60xx-jdcloud_re-ss-01-squashfs-sysupgrade.bin`
- 其他 `jdcloud_re-ss-01` 相关镜像（factory/initramfs 等，取决于构建输出）
- `config.buildinfo`、`build.config`、`immortalwrt-qualcommax-ipq60xx.manifest`

## 刷机说明

1. 从 Releases 的 `latest` 标签下载最新固件压缩包并解压。
2. 备份当前路由器配置（例如 `sysupgrade -b /tmp/backup.tar.gz` 后取回本地）。
3. 在已运行的 ImmortalWrt 上使用生成的 **sysupgrade** 镜像刷入。由于切换到
   NSS 需要干净的配置，建议使用 `sysupgrade -n`，不要保留旧的
   `flow_offloading` 等配置。
4. 保留 U-Boot Web + initramfs 救砖路径；刷机前确认当前 bootconfig
   `primaryboot=0`（使用 `0:HLOS` / `rootfs` 槽位）。本分支的
   `platform.sh` 固定写入 slot 0。
5. 新镜像的 rootfs squashfs 大小会变化，刷入后 overlay 偏移可能改变；启动后
   需要重新运行 `post_flash_immortalwrt.sh`（或重新格式化 overlay 分区），
   数据分区 `p27` 不受影响。
6. 如刷机后 WAN 被迁移成空的 `br-wan` 桥导致 PPPoE 失败，将
   `network.wan.device` 改回 `wan` 并删除 `br-wan` 设备配置即可。
7. 512MB 设备上 `/tmp` 是 tmpfs，上传较大的 sysupgrade 镜像前注意内存是否
   足够；如果镜像较大，先停掉不必要的服务并确认 `/tmp` 剩余空间。

## NSS 使用注意事项

- NSS 与 OpenWrt 自带的软件/硬件 flow offloading 冲突。启动后确认
  `/etc/config/firewall` 中 `flow_offloading`、`flow_offloading_hw` 为 `0`，
  并关闭 packet steering；建议刷机时使用全新配置。
- Bridge VLAN filtering 请使用 DSA 语法。
- NSS 固件和驱动为第三方/厂商闭源组件，不属于官方 ImmortalWrt 支持范围；
  部分功能（如 IPsec、PVXLAN、TLS 等）在 NSS 固件中不可用，以对应
  nss-packages 的支持矩阵为准。
- 刷入后可在设备上检查：
  - `uname -a` 确认内核版本；
  - `lsmod | grep -E 'qca_nss|qca-nss|ecm'` 确认 NSS 模块加载；
  - `dmesg | grep -i nss` 查看 NSS 初始化日志；
  - 检查 PPPoE WAN 和 2.4G/5G WiFi 正常，再进行吞吐量测试。

## 本地开发与同步上游

本地仓库已配置 `origin` 指向本仓库、`upstream` 指向官方
`immortalwrt/immortalwrt`。日常修改在 `master` 分支进行；当前 NSS 补丁栈的
基线是官方 `openwrt-25.12` 分支，同步上游时执行：

```sh
git fetch upstream openwrt-25.12
git rebase upstream/openwrt-25.12 master
```

如果上游内核或网络栈变更导致 NSS 补丁冲突，需要先解决补丁冲突并通过 GitHub
Actions 验证构建。
