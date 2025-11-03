# GitHubアップロード手順

## 前提条件
- Gitがインストールされていること
- GitHubアカウントを持っていること

## 手順

### 1. Gitリポジトリの初期化
```bash
git init
```

### 2. ファイルをステージングエリアに追加
```bash
git add sample.md
```

または、すべてのファイルを追加する場合：
```bash
git add .
```

### 3. 初回コミット
```bash
git commit -m "初回コミット: sample.mdを追加"
```

### 4. GitHubでリポジトリを作成
1. GitHubにログイン
2. 右上の「+」をクリック
3. 「New repository」を選択
4. リポジトリ名を入力（例：test）
5. 「Create repository」をクリック

### 5. リモートリポジトリを追加
```bash
git remote add origin https://github.com/あなたのユーザー名/リポジトリ名.git
```

### 6. メインブランチにプッシュ
```bash
git branch -M main
git push -u origin main
```

または、masterブランチの場合：
```bash
git branch -M master
git push -u origin master
```

## 注意事項
- 初回プッシュ時にはGitHubの認証情報（ユーザー名とパスワード/トークン）が必要です
- パスワードの代わりにPersonal Access Tokenを使用することをお勧めします

