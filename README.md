# アンバリーLIVE（Unbary LIVE）ランディング（live.unbarria.com）

YouTube Data API の監査・Quota 増額申請の提出資料として使う **静的サイト**。
アンバリーLIVE の公式ホームページ／プライバシーポリシー／利用規約を、Unletter ランディングと同じ静的ホスティング方式で公開する。

> 表記ルール：日本語は「アンバリーLIVE」、英語表記は「Unbary LIVE」。ドメイン `live.unbarria.com` と YouTube ハンドル `@Unbary` は技術値としてそのまま。

## 構成
```
index.html          ← Home（Hero / About / How It Works / Links / Footer）
privacy/index.html  ← プライバシーポリシー（/privacy）
terms/index.html    ← 利用規約（/terms）
unbary.png          ← アンバリー画像（unbary-live/public/assets/unbary.png より）
```
- ページ間リンクはすべて相対パス。`live.unbarria.com`（ルート配置）でも `unbarria.com/anbarry-live`（サブパス配置）でも動く。
- 採用 URL：**`live.unbarria.com`**。Privacy=`/privacy`、Terms=`/terms`。

## デプロイ要件（Unletter ランディングと同じ方式）
- **ホスト**：`live.unbarria.com`（DNS を GitHub Pages / Cloudflare Pages 等へ向ける）。
- **HTTPS 必須**。
- ビルド不要の純静的サイト。フォルダごとアップロードするだけ。

## 監査チェックリスト（Google Quota 申請提出物）
- [x] 公開 URL が存在する：`https://live.unbarria.com/`
- [x] Privacy Policy へのリンク：`/privacy`
- [x] Terms of Service へのリンク：`/terms`
- [x] YouTube チャンネルへのリンク：`https://www.youtube.com/@Unbary`
- [x] YouTube Data API Services 利用の明記（Home の仕組み欄・Privacy 1章）
- [x] Google プライバシーポリシーへのリンク：`https://policies.google.com/privacy`
- [x] データ削除ポリシー（Privacy 5章：問い合わせ経由で削除請求可）
- [x] 問い合わせ先：`unbary-live@unbarria.com`（※メール側でエイリアス作成が必要）

## ローカル確認
```
cd web/anbarry-live-landing
python3 -m http.server 8080
# → http://localhost:8080/
#   http://localhost:8080/privacy/
#   http://localhost:8080/terms/
```
