# RustDesk Install

Latest version: https://github.com/rustdesk/rustdesk/releases (replace `1.5.4` below)

## Ubuntu

```bash
curl -LO https://github.com/rustdesk/rustdesk/releases/download/1.5.4/rustdesk-1.5.4-x86_64.deb
sudo apt install -y ./rustdesk-1.5.4-x86_64.deb
sudo systemctl enable --now rustdesk
sudo rustdesk --get-id
sudo rustdesk --password 'YourPassword'
```

On Wayland, switch to "Ubuntu on Xorg" at the login screen (gear icon).

## Windows (PowerShell as Administrator)

```powershell
cd $env:TEMP
curl.exe -LO https://github.com/rustdesk/rustdesk/releases/download/1.5.4/rustdesk-1.5.4-x86_64.exe
.\rustdesk-1.5.4-x86_64.exe --silent-install
Start-Sleep 20
cd "C:\Program Files\RustDesk"
.\rustdesk.exe --get-id | Out-String
.\rustdesk.exe --password 'YourPassword'
```

The service starts automatically at boot.

## Connect

On the other device: RustDesk app → enter **ID** → **password**.
