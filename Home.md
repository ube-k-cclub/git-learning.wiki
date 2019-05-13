## はじめに

これは宇部高専コンピュータ部における2019年度の活動の一環として行う予定のGit講習資料です。

他の団体の活動に使われても結構です。使われた際は，お気付きになった点についてフィードバックなどいただければ嬉しいです。

<br>

### 対象とする受講者

- Gitが何なのかはなんとなく知ってる
- 使い方もわからんし何が嬉しいのかもわからん
- Gitは難しいものっぽいという先入観がある
- 簡単なプログラムの読み書きができる
  (題材とするコードはC++で書かれています。入門程度の知識があれば問題ありません)

<br>

### 目次(この講習でできるようになること)

- [Gitを使ってファイルの変更を記録し，確認する](https://github.com/ube-k-cclub/git-learning/wiki/Level1)
- [ファイルの変更を元に戻す](https://github.com/ube-k-cclub/git-learning/wiki/Level2)
- [枝分かれした作業を1本に統合する](https://github.com/ube-k-cclub/git-learning/wiki/Level3)
- [GitHubで自分のコードを公開する](https://github.com/ube-k-cclub/git-learning/wiki/Level4)
- [同じリポジトリを複数人で編集する](https://github.com/ube-k-cclub/git-learning/wiki/Level5)
- [チーム開発でGitのトラブルを起こさない](https://github.com/ube-k-cclub/git-learning/wiki/Level6)

<br>

### 準備しておくこと

- パソコンにGitをインストールしておく
- 端末上から以下のコマンドを入力し，Gitの初期設定を済ませておく
  ``` shell
  git config --global user.name "<username>" // GitHubなどのユーザ名など，個人が識別できる名前
  git config --global user.email "<email>" // 自分のメールアドレス。一般的には，GitHubなどに登録しているもの
  ```
  例えば，以下のようにする。
  ``` shell
  git config --global user.name "hsm-hx"
  git config --global user.email "git-example@example.com"
  ```

