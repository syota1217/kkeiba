# GitHub Pagesで公開する手順

このアプリをGitHub Pagesで公開し、自分専用のWebアプリとしてどこからでも使えるようにする手順です。

## 必要なもの

- GitHubアカウント(無料): https://github.com/signup
- Webブラウザ

## 手順

### 1. GitHubで新しいリポジトリを作成

1. https://github.com にログイン
2. 右上の「+」→「New repository」をクリック
3. 設定:
   - **Repository name**: `umami-keiba`(任意の名前でOK)
   - **Description**: `うまみ予想 ♡ 競馬予想アプリ`(任意)
   - **Public** を選択(GitHub Pagesは無料アカウントだとPublicのみで利用可)
   - 「Add a README file」のチェックは**外す**
4. 「Create repository」をクリック

### 2. ファイルをアップロード

リポジトリ作成後の画面で:

1. 「uploading an existing file」リンクをクリック
2. このフォルダ内のすべてのファイルをドラッグ&ドロップ:
   - `index.html`
   - `manifest.json`
   - `icon.svg`
   - `icon-512.png`
   - `icon-192.png`
   - `apple-touch-icon.png`
   - `favicon-32.png`
   - `favicon-16.png`
   - `README.md`
3. 下の「Commit changes」ボタンをクリック

### 3. GitHub Pagesを有効化

1. リポジトリのページで「Settings」(歯車)タブをクリック
2. 左サイドバーの「Pages」をクリック
3. 「Source」のセクションで:
   - **Branch**: `main` を選択
   - **Folder**: `/ (root)` のまま
4. 「Save」をクリック
5. 数分待つと、ページの上部に公開URLが表示されます:

   ```
   Your site is live at https://<ユーザー名>.github.io/umami-keiba/
   ```

### 4. アクセスして確認

表示されたURLにアクセスすると、アプリが開きます ♡

### 5. スマホのホーム画面に追加(おすすめ)

PWA対応しているので、スマホでアプリのように使えます。

**iPhoneの場合:**
1. SafariでアプリのURLを開く
2. 下の「共有」ボタン(四角に↑のマーク)をタップ
3. 「ホーム画面に追加」をタップ
4. 「追加」をタップ → ホーム画面にアイコンが追加されます

**Androidの場合:**
1. ChromeでアプリのURLを開く
2. 右上の「⋮」メニューをタップ
3. 「ホーム画面に追加」または「アプリをインストール」をタップ

## 更新する場合

ファイルを修正したら:

1. GitHubリポジトリのページで該当ファイルをクリック
2. 鉛筆マーク(Edit)をクリックして編集 → 「Commit changes」
3. または、ファイルごと差し替える場合は「Add file」→「Upload files」

数分後にWeb上のアプリにも反映されます。

## トラブルシューティング

### URLにアクセスしても表示されない

- 公開直後は反映に5〜10分かかる場合があります。少し待ってから再アクセスしてください
- URLが正しいか確認してください(末尾の `/` も含めて)

### アイコンが表示されない

- ファイル名が大文字小文字も含めて正確か確認してください(例: `icon.svg` を `Icon.svg` にすると別ファイル扱いになります)

### データが消えた

- このアプリのデータはブラウザに保存されています。別のブラウザや別の端末では別データになります
- ブラウザのキャッシュをクリアするとデータも消えてしまうので注意

## データのバックアップ

ブラウザのlocalStorageにデータが保存されているため、以下の方法でバックアップを取ることをお勧めします:

1. ブラウザの開発者ツールを開く(F12 または右クリック→「検証」)
2. 「Application」または「Storage」タブを選択
3. 左側の「Local Storage」→ `https://<ユーザー名>.github.io` を選択
4. キー名が `umami_` で始まる項目の値をコピーしてテキストファイルに保存

(将来のバージョンでJSONエクスポート機能を追加するともっと簡単になります)
