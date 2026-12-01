# 占い館

おみくじ、手相撮影、星座、占命機能を持つFlutterアプリ。

## ソース構成
`lib/features/omikuji/`、`palm/`、`zodiac/`、`seimon/`：各占い機能。`lib/features/shell/`：画面遷移。`lib/core/audio/`：音声。

## 開発・検証
Flutter SDKとAndroid開発環境を用意し、リポジトリ直下で `flutter pub get`、`flutter analyze`、`flutter test`、`flutter run` を必要に応じて実行する。
今回のREADME整備ではビルド・実機・公開状態は未検証。

## GitHub起点のAI共同開発
ChatGPT・Codex・Cursorは対象リポジトリと承認済みベースブランチを確認し、既存のAGENTS.md・固有規則を優先する。
1. ローカルのgit status・remoteを確認し、git fetch。なければ正しいURLからclone。
2. 未コミット・未追跡・未push変更や分岐を保護。Windowsの既存Flutter開発フォルダは実パスを確認し、クリーンな作業コピーのみ承認済みブランチへfast-forward同期する。
3. 専用ブランチで実装・ビルド・テスト・必要な実機検証を行い、commit・push・PRで共有。
4. コミットID・検証結果・未確認事項・UI変更時の画像/動画を報告。認証情報・署名鍵・個人データはコミットしない。
5. 強制上書き・無断のmainマージ・本番公開は行わない。実機未検証のコードは完成扱いしない。
