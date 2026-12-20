# 📺 流媒体解锁检测脚本（weiruan-vps-test）

[![Stars](https://img.shields.io/github/stars/weiruankeji2025/weiruan-vps-test)](https://github.com/weiruankeji2025/weiruan-vps-test)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![官网](https://img.shields.io/badge/官网-weiruan.org-blue.svg)](https://weiruan.org)

专为 VPS 玩家和服务器管理员设计的轻量级流媒体解锁检测工具：一条命令检测服务器对全球主流流媒体平台的解锁情况。

## 功能亮点

- 🌍 **全区域覆盖**：内置 120+ 个流媒体检测项，四大模式涵盖北美、亚洲、欧洲三大区域
  - 🇺🇸 北美：YouTube Premium（区域重定向）、Netflix（区分自制剧/完整解锁）、Disney+ / Hulu / HBO Max、Spotify / Tidal / Pandora、ESPN+ / NBA TV / NFL+、TikTok / Peacock / Paramount+ 等
  - 🌏 亚洲：Netflix Asia、哔哩哔哩（港澳台番剧）、日本 Abema TV / Niconico / DMM / U-NEXT / DAZN、台湾 Bahamut / KKTV / LiTV / Line TV、韩国 Naver TV / Coupang Play / Tving、TikTok Asia / Shopee 等
  - 🇪🇺 欧洲：Netflix EU、英国 BBC iPlayer / ITV X / Channel 4 / Sky Go、法国 Canal+ / TF1 / Molotov、德国 ZDF / Joyn / Sky WOW、Viaplay / Rakuten TV / Eurosport 等
- 📏 **点阵对齐排版**（v5.1）：`Name ........... Status` 自适应对齐，解决传统脚本在不同终端竖线错位的问题，配合霓虹色系 UI
- 🤖 **智能模拟**：内置真实浏览器 User-Agent，解决 Paramount+ 等站点报 406 错误
- 📊 **全网动态统计**：接入 CountAPI 记录全网累计测试次数
- 🚀 **极速响应**：基于 curl 核心检测，无 Python/Node 依赖，秒级启动

## 安装 / 使用

无需任何依赖，直接复制到终端运行（支持 Debian / Ubuntu / CentOS / Alpine 等主流 Linux 发行版）：

```bash
bash <(curl -L -s https://raw.githubusercontent.com/weiruankeji2025/weiruan-vps-test/main/weiruan.sh)
```

免责声明：本脚本仅供技术研究和服务器性能测试使用；检测结果仅代表当前网络环境下的连通性，实际观看体验可能受带宽、丢包率等因素影响；威软科技不对使用本脚本产生的任何后果负责。

> 与同类脚本的区别：本仓库**专测流媒体解锁**；要测 CPU/内存/磁盘/网络综合性能请用 [weiruan-vps](https://github.com/weiruankeji2025/weiruan-vps)；更多运维脚本合集见 [weiruan-scripts](https://github.com/weiruankeji2025/weiruan-scripts)。

## 相关项目

- 🧰 [威软工具箱](https://weiruan.org/index.php/tools/) — 威软科技全部在线工具入口
- 🚀 [weiruan-vps](https://github.com/weiruankeji2025/weiruan-vps) — VPS 综合性能测试脚本（系统/CPU/内存/磁盘/网络）
- 🛠️ [weiruan-scripts](https://github.com/weiruankeji2025/weiruan-scripts) — 威软运维脚本合集

## License

[MIT](LICENSE) © weiruankeji2025
