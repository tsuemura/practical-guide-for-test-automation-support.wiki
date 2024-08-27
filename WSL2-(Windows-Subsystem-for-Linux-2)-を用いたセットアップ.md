## WSL2とは

WSL2は、Windows上でLinuxを実行するための動作環境です。Linux仮想マシンを構築する手段は有償・無償問わず様々なものがあるのですが、WSL2はWindowsマシンとLinuxをシームレスにつないでくれるので、開発環境を構築するにあたっては大変便利です。

## WSL2のインストール

PowerShellを管理者モードで起動し、以下のコマンドを実行します。

```powershell
wsl --install
```

インストール後、再起動が必要になります。再起動すると自動的にPowershellが開かれており、ユーザー名とパスワードの設定を求められます。ここで設定するのはLinuxのユーザー名とパスワードで、Windowsのものと同一にする必要はありません。

> [!TIP] これ以降、Linuxのターミナルを起動するには、Powershell上で `wsl` コマンドを実行するだけでOKです。
> 以下のようなプロンプトが出ていれば、WSLが起動している状態です。
>
> ```powershell
> tsuemura@thinkpad:/mnt/c/Users/tsuemura$
> ```

## ライブラリのアップデート

ライブラリのアップデートを行うため、以下のコマンドを入力します。

```powershell
sudo apt update -y && sudo apt upgrade -y
```

`sudo` は、Linuxで管理者権限でコマンドを実行するために使います。パスワードが求められるので、上記で設定したLinux用のパスワードを使ってください。

## ロケールの変更

ハンズオンには日付入力を行う箇所がありますが、日付フォーマットはOSの設定の影響を受けます。また、WindowsとLinuxの設定は異なるので、Windows側だけでなく、Linux側でも日付を設定しておく必要があります。
以下のサイトを参考に、ロケールを日本に設定してください。

https://note.com/hiro20180901/n/n7be2d3f5c58a

## 参考

- WSL開発環境をセットアップする https://learn.microsoft.com/ja-jp/windows/wsl/setup/environment
- VSCode で作業を始める https://learn.microsoft.com/ja-jp/windows/wsl/tutorials/wsl-vscode
- Git で作業を始める https://learn.microsoft.com/ja-jp/windows/wsl/tutorials/wsl-git
- Node.js のインストール https://learn.microsoft.com/ja-jp/windows/dev-environment/javascript/nodejs-on-wsl
- Linux と Bash の使用を開始する https://learn.microsoft.com/ja-jp/windows/wsl/tutorials/linux
