# pdfrx_engine 0.3.9 パッチ

pdf_file_cache.dart の null 安全エラーを修正(cache -> cache!)。
Dart SDK 版差でフロー解析が効かない環境(Flutter 3.50 / Dart 3.12)でのコンパイル失敗を回避。
上流(pdfrx_engine)の修正が取り込まれたら本フォークは削除してよい。
