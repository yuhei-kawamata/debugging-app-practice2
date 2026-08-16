# debugging-app-practice

## 概要

COACHTECH 教材 Tutorial 10-4「デバッグ ハンズオン演習」で作成した成果物です。

## 使用技術

- PHP 8.x
- Laravel 10.x
- デバッグツール（`dd()`, `dump()`, `Log` ファサード）

## 学んだこと

- middlewareを作成して、その中でログの内容を定義することで、コントローラー内でログを定義する必要がなくなる。（コントローラーの前後でログを表示するよう、middleware内で定義⇒ルーティングでそのmiddlewareを通るように定義）

## 動作確認

- dd()とLog::info()を使用して、requestから渡そうとしている変数の内容を確認し、Model内の$fillableの設定が抜けていることを特定した
