# CLAUDE.md

このリポジトリは [digital-go-jp/genai-web](https://github.com/digital-go-jp/genai-web)（源内）の fork です。

## 返答のしかた

- 返答は日本語で行う。
- ユーザーは初心者なので、各手順の意味と理由を説明してから実行する。
- より良い方法があれば提案する。

## 大方針

- 既存の部品を次の順で使う。
  1. 源内が想定している運用（`docs/` の手順、`*.example` のファイル、`self-hosting-template.ts` など）
  2. GitHub の機能（Actions、Secrets、Sync fork など）
- 自作のワークフローやスクリプトは最後の手段とする。提案するときは、なぜ公式の方法にないのか（公式の方法では足りない理由）を説明する。

## セキュリティ

- IP アドレス・メールのドメイン・AWS の ARN などの機密情報はリポジトリに書かない。GitHub Secrets に置く。
- セキュリティの基準は AWS の「Top 10 security items to improve in your AWS account」とする。
- 本物の校務データを源内に入力しない。

## AWS の操作

- AWS の操作は GitHub Actions（OIDC）だけで行う。ローカルや他の手段から直接操作しない。
- デプロイ先は東京リージョン（ap-northeast-1）。
- 費用を抑えるため、使うときだけデプロイし（`Deploy to -selfHostingDev` を手動実行）、使い終わったら `Destroy -selfHostingDev` を実行する。
- Destroy のあと、us-east-1（バージニア北部）に `CloudFrontWafStack` の KMS キーが「有効」のまま残る（源内の仕様）。Claude は操作せず、説明が `Customer managed key for GenAI Web application (dev)` の鍵をコンソールで削除予約するよう、ユーザーにリマインドだけする。

## 本家の更新の取り込み

- 本家の更新は GitHub の Sync fork で取り込む。
- fork 側で依存パッケージを独自に更新しない。

## fork 側で変更してよいファイル

次のファイルだけを変更する。それ以外は本家のままにして、Sync fork で衝突しないようにする。

- `packages/cdk/env-parameters/self-hosting-dev.ts`
- `packages/cdk/parameter.ts`
- `.github/workflows/`
- `CLAUDE.md`
