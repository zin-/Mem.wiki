シンプルな文字列を保存して管理する

# 扱う情報
最小の保存単位である、idとnameのみを扱う 

# 機能
一覧と詳細

## CRUD

- Create
- Refer
- Update
- Delete

### etc

- Archive
- Unarchive
- Duplicate 

## Filter

### Archived

Archived, Unarchived をそれぞれ真偽値で指定する

### Incremental search 

nameを文字列で検索する

### 他の項目を追加・変更しやすいようにする

具体的には？

## Sort

Archived, Unarchived の順が昇順

# 備考
- フレームワーク（list & details）として切り出す 
  - UIから永続層の制御、生成までをパッケージする
