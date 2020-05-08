# 概要
ここではSICPで使用するschemeインタプリタ(gauche)の環境について記載します。

# Ubuntu
以下でインストールした場合、正常に動作しないようです。  
`sudo apt-get install gauche`

以下のサイトで公開されている方法であれば正常に動作しました。  
[http://practical-scheme.net/gauche/download-j.html](http://practical-scheme.net/gauche/download-j.html)

[インストール方法]  
`sudo curl -f https://raw.githubusercontent.com/shirok/get-gauche/master/get-gauche.sh  | bash`

Linux版のgaucheは上下キーで履歴に対応していません。  
**rlwrap**というコマンドをインストールし、  
`rlwrap gosh -i -I "."`  
のように組み合わせて使用することで上下キーの履歴に対応するようです。

設定方法は以下のサイトにありました。  
[http://fanblogs.jp/iorisprogramming/archive/19/0](http://fanblogs.jp/iorisprogramming/archive/19/0)

# Windows(ネイティブ)
以下のサイトで公開されているインストーラを使うと簡単にインストールできます。  
[https://sourceforge.net/projects/gauche/](https://sourceforge.net/projects/gauche/)

[使用感]  
上下カーソルで履歴を表示することができます。図形言語は対応していないようです。  
拡張子scmと関連付けることができますが、イマイチ使い方が分かりません。  
インストールしたインタプリタを起動してコードをコピペした場合、以下のような感じです。
* Cntl+Vでペーストができる
* 右クリックでコンテキストメニューが表示されない

# Java
[Javaアプリケーション組み込み用のLispドライバ](http://www.yuasa.kuis.kyoto-u.ac.jp/~yuasa/jakld/index-j.html?fbclid=IwAR30_ub7q5pyIKh7QjE6waz95nOw1mSuyTPtjR93Vq69ZHbWd50CIZbffQQ)

# Mac