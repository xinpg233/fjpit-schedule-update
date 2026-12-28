# 福信课表 · 应用内更新源

福建信息职业技术学院课表 App「福信课表」的更新清单与安装包发布仓库。

- `update.json` —— 最新版本清单（App 设置页「检查更新」读取）
- `apk/` —— 各版本安装包（文件名带版本号，方便 CDN 缓存）
- `index.html` —— 面向同学的发布下载页（GitHub Pages：https://xinpg233.github.io/fjpit-schedule-update/），自动读取 update.json 显示最新版本

## update.json 字段

| 字段 | 说明 |
| --- | --- |
| `versionCode` | 整数版本号，比 App 当前版本大才会提示更新 |
| `versionName` | 展示版本名，如 `1.3.0` |
| `publishedAt` | 发布日期 |
| `apkSize` | APK 字节数（下载完整性校验） |
| `apkSha256` | APK 的 SHA-256（下载后校验，不匹配会换下一条线路） |
| `notes` | 更新说明，显示在设置页 |
| `mirrors` | 安装包下载线路列表，App 按顺序尝试，失败自动切换 |

## 发布新版本

1. 把新 APK 放到 `apk/fjpit-schedule-vX.Y.Z.apk`
2. 修改 `update.json`（versionCode / versionName / apkSize / apkSha256 / notes / mirrors）
3. 提交推送，并创建同名 Release 上传 APK 作为备用线路
