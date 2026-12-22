# FLEA-MARKET-App

このリポジトリは、Laravelを使用したフリマアプリです。
要件をもとに作ったうえで、発送管理・受け取り確認・評価などの機能の追加や、配色・フォントなどのデザインの刷新を行いました。

## この構成・技術を選んだ理由

| 使ったもの | 理由 |
|---|---|
| Render（アプリの公開） | 開発で使っている Docker のまま動かせて、HTTPS も最初から使えるため。無料プランです。日本のリージョンがないため、日本に近いシンガポールを選びました。 |
| TiDB Cloud（データベース） | アプリとデータベースを別のサーバーに分けるため。MySQL と同じ書き方で使えるので、開発の MySQL からコードを変えずに使えます。最初は Aiven の MySQL を使っていましたが、2026年12月に無料プランが終わったため移しました。 |
| Cloudflare R2（画像の保存） | Render の無料プランは、公開し直すたびにサーバーの中のファイルが消えるため。商品とプロフィールの画像は、サーバーの外の R2 に保存しています。 |
| Stripe（支払い） | カード払いとコンビニ払いを、カード番号を自分のサーバーで扱わずに受け付けるため。コンビニ払いは、入金されたことを Stripe の Webhook で受け取って反映します。 |
| Docker の2段階ビルド | 画面の CSS・JavaScript は Node で作り、できたファイルだけを本番用の PHP の入れ物に移しています。本番に Node を入れないため、軽くなります。 |
| GitHub Actions（テスト） | push のたびにテストを自動で実行するため。Render はテストが通ったときだけ公開に反映する設定にしているので、テストが失敗するコードは公開されません。 |
| GitHub Actions（デモのリセット） | Render の無料プランには定期実行の機能がないため、GitHub Actions で毎日決まった時刻にリセットしています。 |
| SQLite（テスト用） | テストのたびにデータベースのサーバーを用意しなくて済み、速く実行できるため。テストの中だけで使い、開発は MySQL、本番は TiDB Cloud です。 |
| Laravel Fortify（ログイン） | ログイン・会員登録・メール認証を、Laravel の標準の仕組みで安全に作るため。 |

## 要件から変更・追加したこと

- **出品の編集・削除**：出品した商品を、あとから編集・削除できるようにしました。
- **コメントへの返信**：出品者が、商品へのコメントに返信できるようにしました。
- **発送管理**：出品者が発送済みにでき、発送の状況に合わせて画面の表示が変わります。
- **受け取り確認・評価**：購入者が受け取りを確認して出品者を評価でき、商品の詳細画面に出品者の平均の評価を表示します。
- **コンビニ払いの入金確認**：入金が確認できるまでは「入金待ち」として扱い、入金されたら Stripe の Webhook で反映します。
- **メールのお知らせ**：購入・入金・コメント・発送のときに、出品者や購入者にメールを送ります。
- **デモ用ログイン**：会員登録なしで、ボタン1つで出品者・購入者としてログインできます。デモのアカウントのプロフィールは変えられないようにしています。
- **デモ環境の定期リセット**：見た人の出品・購入・コメントを、毎日自動で初期の状態に戻します。
- **画像**：デモの商品の画像を、オリジナルの画像に差し替えました。
- **デザインの刷新**：配色・フォントを変えました。
- **スマホ対応**：スマホの幅でも崩れずに使えるようにしました。


## 使用技術（実行環境）

- フレームワーク：Laravel 13.x

- 言語：PHP 8.3

- Webサーバー：Nginx 1.21.1

- データベース：MySQL 8.0.26

- 環境構築：Docker / Docker Compose

## ER図

```mermaid
erDiagram
    USERS ||--|{ ORDERS : ""
    USERS ||--o{ LIKES : ""
    USERS ||--o{ COMMENTS : ""
    ITEMS ||--o{ LIKES : ""
    ITEMS ||--o{ COMMENTS : ""
    ITEMS ||--o{ CATEGORY_ITEM : ""
    ITEMS ||--o| ORDERS : ""
    ORDERS ||--o| RATINGS : ""
    CATEGORIES ||--o{ CATEGORY_ITEM : ""
    COMMENTS ||--o{ COMMENTS : ""

    USERS {
        bigint id PK
        string name
        string email
        string postcode
        string address
        string building
        string two_factor_secret
        string two_factor_recovery
        string two_factor_confirmed
        string img_url
    }

    ORDERS {
        bigint id PK
        bigint user_id FK
        bigint item_id FK
        string postcode
        string address
        string building
        boolean is_shipped
        boolean is_received
        string payment_status
        string stripe_session_id
        timestamp created_at
        timestamp updated_at
    }

    RATINGS {
        bigint id PK
        bigint order_id FK
        tinyint score
        text comment
        timestamp created_at
        timestamp updated_at
    }

    LIKES {
        bigint id PK
        bigint user_id FK
        bigint item_id FK
        timestamp created_at
        timestamp updated_at
    }

    COMMENTS {
        bigint id PK
        bigint user_id FK
        bigint item_id FK
        bigint parent_id FK
        text comment
        timestamp created_at
        timestamp updated_at
    }

    ITEMS {
        bigint id PK
        bigint user_id FK
        string name
        int price
        string brand
        text description
        string condition
        string img_url
        boolean is_sold
        timestamp created_at
        timestamp updated_at
    }

    CATEGORY_ITEM {
        bigint id PK
        bigint item_id FK
        bigint category_id FK
        timestamp created_at
        timestamp updated_at
    }

    CATEGORIES {
        bigint id PK
        string name
        timestamp created_at
        timestamp updated_at
    }
```

## デモ用ログイン

会員登録をしなくても、ログイン画面の「デモ用ログイン」ボタンから、パスワード入力なしで以下2種類のデモアカウントにログインして一通りの機能を試せます。

| 用途 | アカウント |
|---|---|
| 出品者用 | test@example.com |
| 購入者用 | demo@example.com |

デモアカウントのプロフィール（住所など）は変更できないよう保護しており、また閲覧者による出品・購入・コメントなどの変更内容は、毎日 0:37（日本時間）に自動でシード直後の状態へリセットされます（GitHub Actions の `.github/workflows/demo-reset.yml` で `php artisan demo:reset` を実行）。

## 動作環境

- OS: Windows 11 (WSL2 / Ubuntu)
- Docker Desktop

## 環境構築手順

1. **リポジトリをクローン**

    ```bash
    git clone git@github.com:ymwork-dev/flea-market-app.git
    ```

2. **ディレクトリの移動（Laravelソースコード階層へ）**

    ```bash
    cd flea-market-app/src
    ```

3. **.env ファイルの作成**

    ```bash
    cp .env.example .env
    ```

4. **.env ファイルの修正**

    ```bash
    DB_CONNECTION=mysql
    DB_HOST=flea-market-db
    DB_PORT=3306
    DB_DATABASE=flea_market_db
    DB_USERNAME=flea_market_user
    DB_PASSWORD=flea_market_pass
    ```

    **Stripe決済の設定**
    Stripe決済を使用しているため、.env ファイルの一番下にある以下の4行の値を、ご自身のStripeテスト環境のAPIキー（実数）に書き換えてください。

    ```text
    STRIPE_PUBLIC_KEY=your_stripe_public_key_here
    STRIPE_SECRET_KEY=your_stripe_secret_key_here
    STRIPE_KEY=your_stripe_public_key_here
    STRIPE_SECRET=your_stripe_secret_key_here
    ```

    **コンビニ払いの入金確認（Webhook）**
    コンビニ払いは決済手続き完了時点ではまだ入金されておらず、実際の入金確認はStripeからのWebhook通知で行っています。この転送は`docker-compose.yml`の`stripe-cli`サービスが自動で行うので、手動で`stripe listen`を起動する必要はありません（`docker compose up -d`で一緒に起動します）。上の`STRIPE_SECRET_KEY`が正しく設定されていれば、`.env`の`STRIPE_WEBHOOK_SECRET`もそのままで動作します。

    転送が正しく行われているかは、以下のコマンドでログを確認できます。

    ```bash
    docker compose logs -f stripe-cli
    ```

5. **ディレクトリの移動（Docker設定階層へ戻る）**

    ```bash
    cd ..
    ```

6. **コンテナの起動**

    ```bash
    docker compose up -d --build
    ```

7. **バックエンドPHPライブラリのインストール**

    ```bash
    docker compose exec -u 1000 php composer install
    ```

8. **アプリケーションキーの生成**

    ```bash
    docker compose exec php php artisan key:generate
    ```

9. **画像の表示**

    ```bash
    docker compose exec php sh -c "rm -f public/storage && php artisan storage:link"
    ```

> **補足**
>
> docker compose up -d --build を実行すると、node コンテナで npm install と Vite開発サーバー（npm run dev）が自動的に実行されます。そのため、追加で npm install や npm run dev を実行する必要はありません。

10. **マイグレーション・シーディングを実行**

    ```bash
    docker compose exec php php artisan migrate:fresh --seed
    ```

11. **権限付与（ストレージの書き込みエラー対策）**

    ```bash
    docker compose exec php chmod -R 777 storage
    ```

12. **アプリケーションへのアクセス**

    - アプリケーションURL: http://localhost:8082/
    - メール確認URL (Mailpit): http://localhost:8025/

## テスト実行

```bash
docker compose exec php php artisan test
```

## 機能一覧

- **ユーザー認証・メール認証機能**（新規会員登録、ログイン・ログアウト、セッション管理、Mailpit連携による認証制限）
- **プロフィール管理機能**（会員プロフィールの編集、商品送付先住所の登録・変更）
- **商品出品機能**（商品画像アップロード、カテゴリー複数選択、商品の状態・商品名・ブランド名・説明・価格設定、出品後の編集・削除）
- **商品一覧・詳細表示機能**（出品された全商品の閲覧、キーワードによる商品検索機能）
- **いいね！機能**（商品詳細画面における商品に対するお気に入り登録および解除）
- **コメント機能**（商品詳細画面での出品者への質問投稿、出品者からの返信）
- **商品購入機能**（Stripe決済連携によるクレジットカード支払いとコンビニ支払いの選択、コンビニ払いはStripe Webhookによる入金確認）
- **発送管理機能**（購入された商品の発送手続き、発送状況に応じた画面表示の切り替え）
- **受け取り確認・評価機能**（購入者による商品の受け取り確認、出品者への評価投稿、商品詳細画面での出品者の平均評価表示）
- **メール通知機能**（商品が購入された時・コンビニ払いの入金が確認できた時・商品にコメントが届いた時に出品者へ、商品が発送された時に購入者へ、それぞれ通知メールを送信）
- **デモ用ログイン機能**（会員登録なしにボタン一つでデモアカウントへログイン、デモアカウントの情報改変を防ぐガード、閲覧者による変更内容を毎日自動でリセットする定期処理）

## APIエンドポイント一覧

なし

## HTTPリクエスト・URI一覧

| HTTPメソッド | URI | 概要 |
|---|---|---|
| GET | / | 商品一覧画面（トップページ） |
| GET | /item/{item_id} | 商品詳細画面 |
| GET | /mypage/profile | プロフィール編集画面（初回登録） |
| POST | /mypage/profile | プロフィール情報の更新処理 |
| GET | /mypage | マイページ（購入・出品履歴閲覧） |
| GET | /sell | 商品出品画面 |
| POST | /sell | 商品出品の保存処理 |
| GET | /sell/{item_id}/edit | 商品編集画面 |
| PUT | /sell/{item_id} | 商品編集の保存処理 |
| DELETE | /sell/{item_id} | 商品削除処理 |
| GET | /purchase/{item_id} | 商品購入画面 |
| POST | /purchase/{item_id} | 商品購入処理（Stripe決済実行） |
| GET | /purchase/success/{item_id} | 商品購入完了画面 |
| POST | /item/{item_id}/ship | 発送済みにする処理（出品者のみ） |
| POST | /item/{item_id}/receive | 受け取り確認・出品者への評価投稿処理（購入者のみ） |
| POST | /comment/{item_id}/comment | 商品へのコメント投稿処理 |
| POST | /comment/{item_id}/comment/{comment_id}/reply | コメントへの返信処理（出品者のみ） |
| POST | /like/{item_id}/like | 商品へのいいね！登録・解除処理 |
| GET | /purchase/address/{item_id} | 送付先住所変更画面 |
| POST | /purchase/address/{item_id} | 送付先住所の更新処理 |
| POST | /purchase/payment/store-session | 決済セッション情報の保存処理 |
| POST | /stripe/webhook | Stripeからの決済状況通知の受信（コンビニ払いの入金確認） |
| GET | /email/verify | メール認証誘導画面（要ログイン） |
| GET | /email/go-to-mailpit | メール確認画面（Mailpit）へのリダイレクト |
| POST | /demo-login/{type} | デモ用ログイン処理（出品者/購入者を選んでパスワード無しでログイン） |

