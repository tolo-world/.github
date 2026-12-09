# Installer un poste Tolo

Source officielle des commandes d'installation. Comparer l'empreinte de la clé de signature avec celle affichée sur https://fluxiopro.com/poste avant de lancer.

Empreinte de la clé de signature : `SHA256:HNsM4Vf8WS+HvlSrRYd864vHCX70N5tf6+I7HddJ6I0`

Clé publique (`allowed_signers`) :

```
tolo-setup ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIGAQ4EQWBxbFkrwXk+x5f3GVWnIL7uB3DNj9JRpogFDg tolo-setup
```

## macOS et Linux

```sh
(d=$(mktemp -d)&&cd "$d"&&u=https://fluxiopro.com&&curl -fsSL -D H $u/setup/SHA256SUMS -o SHA256SUMS&&curl -fsSL $u/setup/SHA256SUMS.sig -o SHA256SUMS.sig&&curl -fsSL $u/setup.sh -o setup.sh&&echo 'tolo-setup ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIGAQ4EQWBxbFkrwXk+x5f3GVWnIL7uB3DNj9JRpogFDg tolo-setup' >A&&ssh-keygen -Y verify -f A -I tolo-setup -n tolo-setup -s SHA256SUMS.sig <SHA256SUMS >/dev/null&&grep -qxF "$( (sha256sum||shasum -a 256)<setup.sh|cut -c1-64)  scripts/setup/setup.sh" SHA256SUMS||{ echo 'tolo setup : arrêt (téléchargement, ssh-keygen, signature ou somme refusés, ou installation en échec)' >&2;false;}&&TOLO_SUMS_DIR=$d bash setup.sh)
```

## Windows (PowerShell)

```powershell
& {$ErrorActionPreference='Stop';$ProgressPreference='SilentlyContinue';[Net.ServicePointManager]::SecurityProtocol=[Net.SecurityProtocolType]::Tls12;try{$u='https://fluxiopro.com';$d=Join-Path $env:TEMP ('tolo-'+[guid]::NewGuid().ToString('N'));md $d|Out-Null;$r=iwr -UseBasicParsing "$u/setup/SHA256SUMS" -OutFile "$d\SHA256SUMS" -PassThru;iwr -UseBasicParsing "$u/setup/SHA256SUMS.sig" -OutFile "$d\SHA256SUMS.sig";iwr -UseBasicParsing "$u/setup.ps1" -OutFile "$d\setup.ps1";[IO.File]::WriteAllText("$d\A",'tolo-setup ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIGAQ4EQWBxbFkrwXk+x5f3GVWnIL7uB3DNj9JRpogFDg tolo-setup');$p=Start-Process "$env:SystemRoot\System32\OpenSSH\ssh-keygen.exe" -ArgumentList "-Y verify -f `"$d\A`" -I tolo-setup -n tolo-setup -s `"$d\SHA256SUMS.sig`"" -RedirectStandardInput "$d\SHA256SUMS" -RedirectStandardOutput "$d\o" -NoNewWindow -Wait -PassThru;if($p.ExitCode -ne 0){throw 'signature de SHA256SUMS invalide'};$h=(Get-FileHash "$d\setup.ps1").Hash.ToLower();if(-not(([IO.File]::ReadAllText("$d\SHA256SUMS") -split "`n" | ForEach-Object {$_.TrimEnd("`r")}) -contains "$h  scripts/setup/setup.ps1")){throw 'somme de setup.ps1 fausse'};$env:TOLO_SUMS_DIR=$d;$env:TOLO_COMMIT=[string]$r.Headers['x-tolo-commit'];iex([IO.File]::ReadAllText("$d\setup.ps1"))}catch{Write-Host "tolo setup : arrêt ($($_.Exception.Message))" -ForegroundColor Red}}
```

Chaque commande vérifie la signature de `SHA256SUMS` (`ssh-keygen -Y verify -n tolo-setup`) puis la somme du script avant de l'exécuter. Fichiers à l'octet : `oneliner.sh.txt`, `oneliner.ps1.txt`.
