# TeamDev1

##  今回使用のDocker環境
- PHP : 8.3.25-apache  
- mysql-server : 8.0  
- composer : 2   　下記GitHubより参照しました  
    https://github.com/vlucas/phpdotenv  
- ライブラリ
  - 環境変数 phpdotenv 
  - PHPUnit phpunit 
  - PHP_CodeSniffer 

## ディレクトリ構造
```
/TeamDev1
├── docker
│   ├── app (コンテナ)
│   │   ├── Dockerfile : appコンテナを立ち上げる設定ファイル
│   │   ├── php.ini
│   │   └── run-apache2.sh
│   └── db (コンテナ)
│       ├── mysql_data : mysqlのイメージをそのまま使用するファイル
│       │   └── .gitignore
│       ├── db-variables.env
│       └── my.cnf
├── src
│ *****************************************************************************
│   ※ /src以下に.phpや.js、.css、imageファイルを配置する
│     →→→Dockerfileのコンテナ内/var/www/html にマウントされるから
|
│   ├──index.php : PHPファイルはsrc/の直下またはサブディレクトリに置く
│   │ 
│  ******もしHTMLとPHPを分けるなら*****
|   ├── templates/ : HTML テンプレート
|   │   ├── header.php
│   |   ├── footer.php
|  ***********************************
│   ├── css/           
│   │   └── style.css
│   ├── js/
│   │   └── app.js
│   └── images/
│       └── logo.png
│ ********************************************************************************
│ 
│   │   ├── vendor：Composer 管理のライブラリ置き場
│   │   ├──bin
│   │   │   ├── phpunit : PHPunitの実行ファイル
│   │   │   ├── phpcbf : PHPcs自動修正コマンド(phpcbf)の実行ファイル  
│   │   │   └── phpcs : PHPコードのコーディング規約をチェックする実行ファイル
│   │   ├── composer
│   │   ├── phpoption
│   │   ├── vlucas
│   │   │   └── phpdotenv
│   │   └── autoload.php : ライブラリを自動で読み込むファイル
│   ├── .env： プロジェクトの環境変数をまとめて管理するための設定ファイル
│   └── .gitkeep
│   ├── composer.json : Composerで依存関係を管理するためのファイル
│   └── composer.lock : Composerで依存関係を管理するためのファイル
├── docker-compose.yml :Docker-composeの設定ファイル
├── Dockerfile
└── README.md : Docker イメージを作るための設定ファイル
```

## 環境構築
独学エンジニアのコードを使用しました。  
※有料コンテンツのためURLは載せていません。

**※事前にpullしておくと、ERRORが起きにくい**
```
docker pull php:8.3.25-apache
docker pull composer:2
```

**初期設定でしてほしいこと**
```bash
# Docker イメージのビルド
docker-compose build

# Docker コンテナの起動
docker-compose up -d

# 立ち上げっているコンテナが分かる
docker-compose ps
```

```bash
# Docker コンテナ内でコマンドを実行する
# -vはバージョンを表示する
docker-compose exec app php -v

# Docker コンテナの停止・削除
docker-compose down
```


```
# 初回動作確認
http://localhost:50080/index.php
  →→→仮)カフェのWebサイトが表示される
```


## Docker でよく使うコマンド

```bash
# コンテナの一覧と起動状態を確認する
docker-compose ps

# ログを確認する
docker-compose logs app

# コンテナ内で bash を操作する（コンテナ起動中のみ）
docker-compose exec app /bin/bash
```

## Docker で困ったら

### コンテナがうまく起動しないとき

下記のコマンドでログを確認して、ログに合わせて対応します。

```bash
# コンテナの起動状態を確認する
docker-compose ps

# 起動していないコンテナのログを確認する
docker-compose logs app
docker-compose logs db
```

対応したらコンテナを起動します。

```bash
# Docker コンテナの起動
docker-compose up -d

# コンテナの起動状態を確認する
docker-compose ps
```

Dockerfile 周りの対応を行った場合は、イメージから作り直します。

```bash
# Docker コンテナの停止・削除
docker-compose down

# Docker イメージのビルド
docker-compose build

# Docker コンテナの起動
docker-compose up -d

# コンテナの起動状態を確認する
docker-compose ps
```

### 上記の対応をしてもコンテナが起動しない場合

Docker 関連のファイルが変更されている可能性があるので、初期の状態に戻します。

```bash
# dokugaku-engineer/server-side リポジトリをクローンする
git clone https://github.com/dokugaku-engineer/server-side.git

# part 2 のソースコードを任意のディレクトリにコピーする
cp -r sever-side/part2 -t ~/Documents/code

# part2 のディレクトリに移動します
cd  ~/Documents/code/part2
```


### それでも起動しない場合

* Docker Desktop を再起動します
* PC を再起動します

### ハードディスクの容量が逼迫したら

不要なイメージ、コンテナなどを削除します。

```bash
# Docker の不要なイメージ、コンテナなどを削除する
docker system prune
```

### ポートが重複して起動しない場合

* PC を再起動します
* ポートを使用しているプロセスを調べて kill します
* docker-compose.yml の ports の左側の番号を変更します

※Apacheがある日突然レスポンスを返さなくなった場合もポートの重複が原因の可能性が高い

### dbコンテナが起動しない場合

下記のエラーでdbコンテナが起動しない場合

```bash
2017-11-20 02:56:52 1 [ERROR] InnoDB: auto-extending data file ./ibdata1 is of a different size 0 pages
 MB) than specified in the .cnf file: initial 768 pages, max 0 (relevant if non-zero) pages!
2017-11-20 02:56:52 1 [ERROR] InnoDB: Could not open or create the system tablespace. If you tried to a
 to the system tablespace, and it failed here, you should now edit innodb_data_file_path in my.cnf back
and remove the new ibdata files InnoDB created in this failed attempt. InnoDB only wrote those files fu
did not yet use them in any way. But be careful: do not remove old data files which contain your precio
2017-11-20 02:56:52 1 [ERROR] Plugin 'InnoDB' init function returned error.
2017-11-20 02:56:52 1 [ERROR] Plugin 'InnoDB' registration as a STORAGE ENGINE failed.
2017-11-20 02:56:52 1 [ERROR] Unknown/unsupported storage engine: InnoDB
2017-11-20 02:56:52 1 [ERROR] Aborting
```

MySQLの古いデータを削除します。

```bash
# MySQLの以前のデータを削除する
rm -rf docker/db/mysql_data
```

Dockerの不要なイメージ、コンテナ、ネットワーク、ボリュームを削除します。

```bash
# Docker コンテナの停止・削除
docker-compose down

# Docker の不要なイメージ、コンテナ、ネットワーク、ボリュームを削除する
docker system prune --volumes
```

MySQLのデータの同期をやめるために、 `docker-compose.yml` の下記3行目を削除します

```bash
db:
  volumes:
    - ./docker/db/mysql_data:/var/lib/mysql # ← この行を削除します
```

イメージから作成し直します。

```bash
# Docker イメージのビルド
docker-compose build

# Docker コンテナの起動
docker-compose up -d

# コンテナの起動状態を確認する
docker-compose ps
```
