# LUMINE hair & spa — 美容室サイト（ポートフォリオ作品）

架空の美容室「**LUMINE hair & spa（ルミネ ヘア＆スパ）**」のコーポレートサイトです。
ポートフォリオ用に制作した、**AIチャットボット付き**の1ページ型レスポンシブサイトです。

> ⚠️ 店名・住所・電話番号・スタイリスト・料金などはすべて**架空のサンプル**です。

## 特徴

- モダンで洗練された暖色ナチュラル系デザイン（アイボリー × ブラウン × ゴールド）
- スマートフォン対応のレスポンシブレイアウト
- フルセット構成：コンセプト / メニュー・料金 / スタイリスト / ギャラリー / お客様の声 / アクセス・予約
- **AIチャットボット「ルミネちゃん」**（Claude API によるストリーミング応答）

## 技術構成

- フロントエンド：バニラ HTML / CSS / JavaScript（フレームワークなし）
- チャットAPI：[Anthropic Claude API](https://www.anthropic.com/)（`@anthropic-ai/sdk`）
- ローカルサーバー：Express（`server.js`）
- デプロイ：Vercel（`api/chat.js` をサーバーレス関数として配信）

## ローカルでの起動

```bash
# 1. 依存パッケージをインストール
npm install

# 2. 環境変数を設定（.env.example をコピーして API キーを記入）
cp .env.example .env
#   .env の ANTHROPIC_API_KEY を自分のキーに書き換える

# 3. サーバーを起動
npm start
#   → http://localhost:3000 で表示
```

## ディレクトリ構成

```
.
├── index.html          # サイト本体（1ページ）
├── styles.css          # スタイル
├── main.js             # ナビ開閉 / スクロール演出 / チャット制御
├── system-prompt.js    # チャットボットの人格・店舗情報
├── server.js           # ローカル開発用サーバー（Express）
├── api/
│   └── chat.js         # Vercel 用サーバーレス関数（Claude API 中継）
└── vercel.json         # Vercel 配信設定
```

## デプロイ（Vercel）

1. このリポジトリを Vercel にインポート
2. 環境変数 `ANTHROPIC_API_KEY` を設定
3. デプロイ（`vercel.json` の設定で静的ファイルと `/api/chat` が配信されます）
