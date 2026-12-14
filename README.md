# tc191-pkgs

tc1911 的个人 Arch Linux 软件源。

**仓库只存配方**（PKGBUILD、构建脚本、补丁），不发布二进制。客户端用 paru 的
**PKGBUILD 仓库**功能接入：`paru -S` 装机、`paru -Syu` 升级，体验和 AUR 一样，
但配方直接从这里的 git 仓库拿，不需要 AUR 账号。

> 旧的二进制源（`gh-pages` 分支 + pacman 的 `[tc191]` 节）已于 2026-12-10 停用。
> 之前配过 `[tc191]` 的机器要把那一节从 `/etc/pacman.conf` 里删掉，否则 `pacman -Syu` 会报错。

## 客户端接入

`~/.config/paru/paru.conf` 里加一段：

```ini
[tc191]
Url = https://github.com/tc1911/tc191-pkgs
SkipReview
```

然后：

```bash
paru -Sya              # 只刷新 PKGBUILD 仓库（普通 -Sy 也会顺带刷新）
paru -S open-vt-bin    # 例如
```

几点行为：

- 仓库里的包**优先级高于 AUR**，可以用来覆盖同名 AUR 包
- `SkipReview` 跳过每次构建前的 diff 审查；不想跳过就删掉这行，paru 会把改动摊给你看
- 只有 paru 认这个；yay 没有对应功能，纯 pacman 也吃不了配方

## 里面的包

| 包 | 说明 |
|---|---|
| `open-vt-bin` | [OpenVT](https://github.com/erodozer/open-vt) 虚拟主播软件。打了补丁：虚拟摄像头输出、双摄支持 |
| `openseeface` | OpenSeeFace 面捕（facetracker），源码构建 |
| `bililive` | Bilibili 直播弹幕 TUI 客户端，Rust 重写版（弹幕 / 扫码登录 / 分区 / 开播取推流码 / OBS 联动）|
| `frpc-gui` | [frpc-gui](https://github.com/tc1911/frpc-gui) frpc 的 GPUI 图形前端：主页启停隧道，设置页填服务器与端口映射，守护进程常驻，关掉界面不影响已建立的隧道 |
| `b-launcher` | [B Launcher](https://github.com/cubk1/b-launcher) 轻量 Minecraft 启动器，纯 C++ 原生 UI（ImGui + SDL3）。ZeroTier 联机所需的 libzt 固定 commit 打进 source，离线可构建 |
| `open-frp-cross-platform-launcher` | [OpenFrp CPL](https://github.com/ZGIT-Network/OpenFrp-CrossPlatformLauncher) 跨平台 frpc 启动器（Rust + Tauri 2）。重打包上游 `.deb`，**许可证是 Apache-2.0 + Commons Clause，仅限非商业** |
| `flclash-bin` | [FlClash](https://github.com/concord-net/FlClash) 代理客户端，重打包上游 `.deb`。覆盖 AUR 同名包，当前是预览版 0.9.6-pre.3+1：稳定版 0.9.5 的 Flutter 3.50.0 在 Wayland 下窗口不映射（上游 #3124），修复从 0.9.5-pre.1 起。上游发正式版后改 pkgver/sha256 即可 |

下架的包：

- `bilibili-live-tui-plus`（Go 版）2026-10-03 起停更，被 `bililive` 取代。配方留作参照，别再装
- `auto-vtb-bin` 2026-10-05 下架：psd2live 上游已内置 MCP，不再维护下游包
- `psd2live-bin` 2026-12-10 下架：不再维护，改用 AUR 上的 `psd2live-bin`

补丁明细见 `docs/PATCHES.md`。

## 构建

每个包各自独立，直接 `makepkg` 就能编：

```bash
cd b-launcher && makepkg -si
```

需要重打包上游产物（deb / release）的包另带辅助脚本：

```bash
bash open-vt-bin/make_openvt_pkg.sh
bash bililive/make_bililive_pkg.sh                      # GitHub 上得先有对应 tag
bash open-frp-cross-platform-launcher/make_openfrp_pkg.sh
```

## 维护

改完配方 push 到 `main`，客户端下次 `paru -Sya` 或 `paru -Syu` 就会看到新版本。
`.SRCINFO` 必须一起提交（paru 有 `GenerateSrcinfo` 可以救，但别指望它）：

```bash
cd <包目录> && makepkg --printsrcinfo > .SRCINFO
```
