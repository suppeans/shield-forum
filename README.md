# SHIELD NEWS — 日本ITニュース

日本のIT業界の動きを、出典付きで届けるニュース集約サイトです。AI・生成AI、サイバーセキュリティ、IT企業、半導体、クラウド、ソフトウェア開発、DX、政策、IT人材、スタートアップを扱い、日本本土のニュースを優先しています。

**公開サイト： [shieldnews.eu.cc](https://shieldnews.eu.cc/)**

## 主な機能

- 1.今日の注目ニュースとカテゴリー別ニュース一覧
- 2.要約・核心となる事実・注目する理由・原文リンクを明示したニュース詳細
- 3.キーワード検索、タグ、日付別アーカイブ

ニュースは原発信者の情報を確認して要約し、原文の全文を転載しません。新たな確認済み情報がない場合は、既存の記事を維持します。


## プロジェクトの狙い

日本のIT業界の動きを、出典をたどりながら短時間で把握できるように、ニュースの要点と背景を整理して届けます。

## 設計・運用のポイント

原発信者の情報を確認し、要約・主な事実・注目する理由と出典を併記します。新たに確認できる情報がない場合は、既存の記事を維持します。

ニュースデータは標準ではリポジトリ内のJSONを使用し、必要に応じてSupabaseを利用できます。Vercel上に公開し、mainブランチの更新から自動デプロイします。

## 技術構成

アプリケーションにはNext.js（App Router）、React、TypeScriptを使用しています。表現・データにはThree.js、JSON、オプションのSupabaseを利用します。

実行環境はNode.js 24.x、公開先はVercelです。品質確認用にESLint、TypeScript、Vitest、Playwrightのスクリプトを用意しています。

## ローカル開発

Node.js 24.xとnpmを用意し、リポジトリのルートで `npm ci`、続いて `npm run dev` を実行します。開発サーバーは通常 http://localhost:3000 で確認できます。

環境変数の例は [.env.example](.env.example) を参照してください。標準のニュース保存はJSONです。Supabaseなどの設定とデプロイ方法は [デプロイ手順](docs/deployment.md) を参照してください。

## 品質確認

`npm run lint` で静的解析、`npm run typecheck` で型チェック、`npm test` でVitest、`npm run e2e` でPlaywrightを実行できます。E2E実行にはPlaywrightのブラウザーが必要です。

## ディレクトリと関連資料

`src/` はアプリケーションとニュースデータ、`scripts/` は運用スクリプト、`tests/` と `e2e/` はテスト、`supabase/` はデータベース関連のファイルです。

運用の詳細は [日次ニュースのワークフロー](docs/daily-news-workflow.md)、[ニュース取り込み](docs/news-import.md)、[デプロイ手順](docs/deployment.md)、[デザイン](DESIGN.md) を参照してください。
