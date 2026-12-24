# debugging-app-practice

## 概要

COACHTECH 教材 Tutorial 10-4「デバッグ ハンズオン演習」で作成した成果物です。

- エラーが発生したユーザー登録機能をデバッグして、正常に登録・一覧表示できるように修正しました。

## 使用技術

- PHP 8.x
- Laravel 10.x
- デバッグツール（`dd()`, `dump()`, `Log` ファサード）

## 学んだこと

- エラー画面から原因箇所を特定する
- 一時的なデバッグコード（`dd()` や検証用ログ）を残さず整理する重要性と、複数プロジェクトを切り替える際の Sail 停止（ポート競合防止）の習慣

## 動作確認

- `debugging-app-practice` ディレクトリで Sail を起動する（`./vendor/bin/sail up -d`）。
- ブラウザで `http://localhost/users/create`にアクセスして、名前・メールアドレス・パスワードを入力して登録ボタンを押す。
- エラーが出ずに `/user` へリダイレクトされ、登録したユーザーが一覧に表示されることを確認する。

## スクリーンショット

<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/b2bd079c-3ca0-4285-b133-6d7faf23759e" />
<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/077bf41d-cc3c-4ed5-b848-2cccef816947" />
