# iOS 构建、签名与续签（本分支）

本仓库同步了上游 **什锦铺 / novel-sound 1.0.207+212** 的源码，iOS 侧沿用上游
官方的静态核心与 `media_kit` 播放支持。上游本身没有发布 iPhone 安装包；这里是
非官方、面向自签的 iOS 构建分支。

## 环境

- macOS + Xcode（本地验证 Xcode 27）
- Flutter **3.50.0**（`~/flutter-3.50`）
- CocoaPods 1.15+；系统 Ruby 2.6 需 UTF-8 环境
- 预编译 iOS 核心已随仓库放在 `prebuilt/core/`，不需要 Rust 工具链

## 构建

```bash
cd ~/fqapp-novel-sound-ios
bash scripts/prepare_ios_core.sh
cd ios
RUBYOPT=-rlogger LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8 pod install
cd ..
export PATH="$HOME/flutter-3.50/bin:$PATH"
flutter pub get
xcodebuild \
  -workspace ios/Runner.xcworkspace \
  -scheme Runner \
  -configuration Release \
  -destination "id=<iPhone UDID>" \
  -derivedDataPath build/device \
  -allowProvisioningUpdates \
  -allowProvisioningDeviceRegistration \
  DEVELOPMENT_TEAM=<TEAM_ID> \
  CODE_SIGN_STYLE=Automatic \
  build
```

Xcode 27 的 `lipo -verify_arch` 不再接受两个架构参数，本仓库已把
`scripts/prepare_ios_core.sh` 里的校验拆成两次。

## 签名

`ios/Flutter/Signing.xcconfig` 是本地文件（已忽略），从
`Signing.xcconfig.example` 复制并填入自己的 Team ID。免费 Apple ID 的
开发描述文件 7 天有效；到期用 `renew.command` 或桌面「续签什锦铺」覆盖安装。

Bundle ID 示例为 `com.weixiaoxun.tomatotown`，请换成自己的唯一 ID。**不要改
已经安装并含有数据的 App 的 Bundle ID**：iOS Keychain access group 会变，旧
Hive 密钥可能读不到。必须先备份，见 [RECOVERY.md](RECOVERY.md)。

公开仓库只发布源码和 **unsigned IPA**；签名 IPA 包含描述文件和设备信息，
永远不要上传。

## 从旧版「番茄小镇」升级

旧版使用加密 Hive 盒子（`*_enc.hive`）。当前上游版本启动时会执行
`LegacyEncryptedHiveMigration`，用旧 Keychain 密钥把加密盒迁移成明文
`shelf.hive`、`history.hive`、`read_time.hive` 等。迁移前请备份旧容器。

如果旧密钥已经读不到，不要先启动新版本；按 [RECOVERY.md](RECOVERY.md) 恢复。
迁移成功后，旧 `*_enc.hive` 会删除，数据由新的明文盒子接管。


## 下载未签名 IPA

- Release：[v1.0.207-ios](https://github.com/wwx7533234/fqapp-ios/releases/tag/v1.0.207-ios)
- 文件：`fqapp-1.0.207+212-ios-unsigned.ipa`
- SHA256：`c1f34d2d23d2448bb92bd2d487aa343a2bf94a8c6d1a82d1a5b6534fefe34d59`
- 这是未签名包，不含证书或描述文件；安装前必须用你自己的 Apple ID 自签。
- Sideloadly 请勾选 **Change Bundle ID**；不要把示例 Bundle ID 直接用于你自己的账号。
- 升级旧版前先读 [RECOVERY.md](RECOVERY.md)，尤其是 Keychain/Hive 迁移部分。
