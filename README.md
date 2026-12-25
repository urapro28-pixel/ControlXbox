# Gamepad Desktop Control

Control a Windows PC entirely with a gamepad — including the desktop, Task Manager, and an on-screen keyboard.
Built for **Flydigi Apex 4**, but works with **any XInput or DirectInput/WinMM gamepad**.

No installation needed: `.NET`, drivers, and all libraries are bundled inside one self-contained `.exe` (Windows 10/11, 64-bit).

---

## What it does

- **Full desktop & app control from the couch** — move the cursor, left/right click, double-click, scroll, switch between desktop icons and controls inside apps/browsers, and type with an on-screen keyboard.
- **Works on top of Task Manager** — runs elevated (`requireAdministrator`), so you can still control the system when something freezes.
- **Transparent bright-blue icon highlight** on the desktop only (no magenta artifacts, never shown over application windows).
- **Games always come first** — automatically yields control to games, emulators, and any app using XInput / DirectInput / SDL / Unity / Unreal / fullscreen or borderless windows. System apps (Task Manager, Explorer, Settings, terminals) do **not** steal control.
- **Mouse and regular keyboard always keep working** alongside the gamepad.
- **Sensitivity settings** — cursor speed (20–300%) and D-Pad switching speed (50–200%), saved in the registry.
- **Interface language** — follows your Windows UI language by default (`AUTO`), with manual `RU` / `EN` override.
- **Auto-start & wake-on-connect** — a tiny background watcher starts the main app as soon as a gamepad is plugged in / turned on, even if the app was closed.
- **Clean dark UI** — custom title bar with Minimize / Close on the right, no white system title strip; minimize keeps a taskbar button, close (X) fully exits both the app and the watcher.

---

## Download

1. Open the **[Releases](../../releases/latest)** page of this repository.
2. Download **`GamepadDesktopControl.exe`** (≈ 69 MB) — or `GamepadDesktopControl.zip` if you want an archive with the README.
3. Put it anywhere (e.g. your Desktop) and double-click it. Nothing else is required.

> Source code is also in this repository. To build it yourself you need the .NET 8 SDK (see *Build from source*).

---

## First run / setup

1. **SmartScreen warning** ("Windows protected your PC" / unknown publisher): click **More info → Run anyway**. The file is not code-signed, so this is expected.
2. **UAC prompt** ("Do you want to allow this app…?"): click **Yes**. Administrator rights are required to draw over Task Manager and other elevated windows.
3. Enable **"Start with Windows (launch app when a gamepad is connected)"** if you want automatic launching.
   - Windows silently blocks elevated apps in the classic `HKCU\...\Run` key, so the app creates a **Task Scheduler** task named `GamepadDesktopControl` (`ONLOGON`, *Run with highest privileges*) that launches the background watcher. No UAC prompt at logon.
   - The watcher polls for a gamepad and launches the main app automatically when one connects; it does not create a duplicate if the app is already running.
4. Language defaults to **`AUTO`** = your Windows display language (Russian → RU, anything else → EN). Click `RU` or `EN` to override; click `AUTO` to follow the system again.
5. Closing with **X** stops both the main app **and** the background watcher (no leftover process in Task Manager). Auto-launch on gamepad connect resumes after the next Windows sign-in, or after you run the app once again with auto-start enabled.

---

## Controls

| Input | Action |
|---|---|
| **Left stick** | Move the mouse cursor (clears the desktop icon highlight) |
| **D-Pad** | Desktop: switch icons in 4 directions (2D grid). Apps/browsers: `Tab` / `Shift+Tab` and arrow keys through focusable controls |
| **A** | Left click / confirm / type the selected key on the on-screen keyboard. Double-tap **A** = double-click / open an icon |
| **X** | Right click |
| **B** | Open / close the full on-screen keyboard |
| **LT / RT** | Scroll down / up |

On the on-screen keyboard: 5 rows (letters, digits, symbols, Space, Backspace, Enter, Shift, language switch RU/EN).

---

## Settings

| Setting | Meaning |
|---|---|
| **Enable gamepad control** | Master on/off. Manually turning it off is respected — plugging in a gamepad will not turn it back on |
| **Start with Windows (launch app when a gamepad is connected)** | Installs/updates the logon scheduled task and starts the background watcher |
| **Enable gamepad control automatically at Windows startup** | If off at startup, the app stays passive until a gamepad appears |
| **Enable control when a gamepad is connected** | Auto-enable on device arrival; can be disabled here or in the tray menu |
| **Cursor sensitivity** | Left-stick cursor speed, 20%–300% |
| **Switching speed** | D-Pad navigation / keyboard repeat rate, 50%–200% |
| **AUTO / RU / EN** | Interface language |

Tray icon (right-click): **Open settings**, **Toggle control**, **Auto-enable on gamepad connect**, **Exit**. Double-click tray icon restores the window.

---

## Troubleshooting & known nuances

| Problem | Cause / Fix |
|---|---|
| **"Windows protected your PC" (SmartScreen)** | The exe is unsigned. **More info → Run anyway**. Optionally check the file hash or build it from source. |
| **UAC prompt on every manual launch** | Expected: `requireAdministrator` is needed to control elevated windows such as Task Manager. Approve it. Disabling it would break Task Manager control. |
| **Antivirus flags the exe** | False positive common for unsigned single-file .NET executables that inject input (`SendInput`) and read gamepad state. Add an exclusion if you trust the source, or build from source. |
| **"Gamepad Desktop Control is already running"** | Single-instance mutex. Close the existing copy via tray **right-click → Exit**, then start again. Close the old copy before replacing the exe when updating. |
| **Autostart does not work after reboot** | Check Task Scheduler → `GamepadDesktopControl` (must be Enabled, *Run with highest privileges*). Run the exe once as admin and re-toggle the auto-start switch to recreate the task. Legacy `HKCU\...\Run` entries are migrated automatically. |
| **Gamepad not detected** | Put Flydigi Apex 4 into **XInput** mode (switch on the controller). Check Windows *Devices and printers*, unplug/replug, or try another USB port. Only the first XInput/WinMM pad with a recognized gamepad name is used. |
| **Control suddenly pauses / "yielded" in status** | By design: a game, emulator, or fullscreen/borderless app requested the gamepad. Close that app or switch away — control resumes automatically. |
| **App turns off when hovering its own icon / "device in use"** | Fixed in current version: the app's own window, tray, on-screen keyboard, and desktop are excluded from the gamepad-ownership check. Update to the latest release. |
| **A process still appears in Task Manager after closing** | Fixed in current version: closing with X stops both the main app and the background watcher (via an `HKCU` stop flag that works across privilege levels). Reboot once if an older watcher from a previous version is still running. |
| **Wrong language** | Click **AUTO** to follow the Windows UI language again, or pick **RU** / **EN** explicitly. Changing language applies immediately, no restart needed. |
| **Sensitivity not applied** | Move the sliders while control is enabled; values are saved in `HKCU\Software\GamepadDesktopControl`. |
| **Admin vs non-admin settings** | All settings are stored in the current user's `HKCU\Software\GamepadDesktopControl`, so they are shared between normal and elevated launches of the same user. |

---

## Build from source

Requirements: **.NET 8 SDK**, Windows 10/11 x64.

```powershell
dotnet publish -c Release -r win-x64 `
  --self-contained true `
  -p:PublishSingleFile=true `
  -p:IncludeNativeLibrariesForSelfExtract=true `
  -p:EnableCompressionInSingleFile=true `
  -o .\publish_single
