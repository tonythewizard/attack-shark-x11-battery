<p align="center">
  <img src="assets/attack_shark_x11.png" alt="Attack Shark X11 shark-fin logo" width="120" />
</p>

<h1 align="center">Attack Shark X11 Battery Monitor — v1.1.1</h1>

<p align="center">
  <strong>Direct USB HID battery telemetry, a live system tray, and a four-theme Qt dashboard for Windows and Linux.</strong>
</p>

<p align="center">
  <a href="https://github.com/tonythewizard/attack-shark-x11-battery/releases/latest"><img src="https://img.shields.io/github/v/release/tonythewizard/attack-shark-x11-battery?label=latest%20release" alt="Latest release" /></a>
  <a href="https://github.com/tonythewizard/attack-shark-x11-battery/actions/workflows/test.yml"><img src="https://img.shields.io/github/actions/workflow/status/tonythewizard/attack-shark-x11-battery/test.yml?label=tests" alt="Tests workflow status" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB.svg" alt="Python 3.10 or later" />
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux-2ea44f.svg" alt="Windows and Linux" />
  <img src="https://img.shields.io/badge/USB-direct%20HID-00599C.svg" alt="Direct USB HID" />
  <img src="https://img.shields.io/badge/PySide6-Qt%20tray-41CD52.svg" alt="PySide6 Qt system tray" />
  <img src="https://img.shields.io/badge/dashboard-4%20themes-8250DF.svg" alt="Four dashboard themes" />
</p>

<p align="center">
  <img src="screenshot.png" alt="Minimal Dark dashboard showing battery percentage, runtime estimate, drain rate, and history" width="920" />
</p>

---

### Why Attack Shark X11 Battery Monitor?

**Attack Shark X11 Battery Monitor** reads the wireless receiver’s HID input reports in a background thread and presents the device-reported battery level in a **PySide6/Qt** tray and dashboard. The dashboard adds local history and a remaining-time estimate so you can see both the current charge and how quickly it is falling.

#### 1. Direct USB HID Telemetry

- **Wireless report decoding** reads receiver `1d57:fa60` and accepts reports beginning with `03 55 40 01` whose fifth byte is a percentage from 0 to 100. On Linux, the monitor uses `hidraw` to leave the kernel mouse input driver attached.
- **Connection handling** keeps the last valid percentage when a transient HID read failure clears and the receiver remains enumerated. If the receiver is waiting for its first report, move the mouse to wake it.
- **Wired charging detection** shows **Charging** when USB device `1d57:fa55` is detected and the wireless receiver is absent. Battery percentage comes from the wireless receiver.

#### 2. System Tray, Alerts & Release Checks

- **Live shark-fin icon** reflects battery and connection state. Double-click it, select the battery entry, or choose **Dashboard** to open the window. Closing the dashboard returns it to the tray when available. Choose **Quit** from the tray menu to exit.
- **Single instance and optional login launch** let a second launch bring the existing dashboard forward. Enable **Launch at login** in the footer to start monitoring at sign-in.
- **Low-battery notifications** use 20%, 10%, and 5% milestones. Each alert can fire again after the battery rises above its milestone and drains back to it.
- **GitHub release checks** run in the background at launch when the last successful check is at least 24 hours old. The dashboard footer also offers a manual check and links to the release when a newer version is available.

#### 3. Battery History, Estimates & Themes

- **History chart** offers `1h`, `6h`, `24h`, `7d`, and `All` views of locally recorded battery samples.
- **Drain rate and remaining time** use a least-squares fit over wireless readings from the most recent hour. Estimates require at least ten minutes of sample history and a measurable decline.
- **Four persistent Qt themes** change the layout, palette, gauge, and chart styling live. The selected theme is restored at the next launch.

---

### Screenshots & Themes

<p align="center">
  <img src="themes-preview.png" alt="Overview of all four dashboard themes" width="920" />
  <br />
  <em>Dashboard previews with sample battery history.</em>
</p>

| Minimal Dark | Tech Blue |
| :---: | :---: |
| <img src="screenshot-minimal_dark.png" alt="Minimal Dark dashboard" width="460" /> | <img src="screenshot-tech_blue.png" alt="Tech Blue dashboard" width="460" /> |
| *Large percentage readout and green history chart.* | *Blue circular gauge and telemetry cards.* |
| **Modern Glass** | **Compact Pro** |
| <img src="screenshot-modern_glass.png" alt="Modern Glass dashboard" width="460" /> | <img src="screenshot-compact_pro.png" alt="Compact Pro dashboard" width="460" /> |
| *Side-by-side gauge and chart with warm accents.* | *Compact status row above a full-width violet chart.* |

---

### Architecture & Core Components

```text
[ X11 USB receiver / wired mouse ]
               |
               v
[ hidapi + device state ] ---> [ CLI: --once / --watch / --check ]
               |
               v
[ Background monitor ] -----> [ Local CSV history ]
               |
          Qt signals
               |
               v
[ Qt tray + dashboard ] <---- [ Local settings ]
               ^
               |
[ Background GitHub release check ]
```

| Component | Path | Purpose |
| :--- | :--- | :--- |
| **HID and application core** | [`app.py`](src/attack_shark_x11/app.py) | Discovers USB devices, parses reports, records history, computes telemetry, and manages the tray, alerts, and release checks. |
| **Qt dashboard** | [`ui_qt.py`](src/attack_shark_x11/ui_qt.py) | Implements the theme layouts, gauges, history chart, and dashboard controls. |
| **Entry points** | [`pyproject.toml`](pyproject.toml), [`__main__.py`](src/attack_shark_x11/__main__.py), [`asx11_battery.py`](asx11_battery.py) | Defines the installed launcher, Python module entry point, and direct checkout launcher. |
| **Linux integration** | [Desktop entry](packaging/linux/attack-shark-x11.desktop), [udev rule](packaging/linux/70-attack-shark-x11.rules) | Adds an application-menu launcher and receiver access for the active desktop session. |
| **Windows packaging** | [PyInstaller spec](packaging/windows/AttackSharkX11.spec), [Inno Setup config](packaging/windows/AttackSharkX11.iss) | Bundles the Python and Qt runtime into a windowed application and packages it as a per-user installer. |
| **Tests and release automation** | [Core tests](tests/test_core.py), [Qt tests](tests/test_ui_qt.py), [Test workflow](.github/workflows/test.yml), [Release workflow](.github/workflows/build-release.yml) | Covers report parsing, transient read failures, telemetry calculations, theme rendering, and tray activation. Builds the Windows installer and SHA-256 checksum. |

#### Platform Capabilities & USB HID Support

| Platform | Wireless receiver `1d57:fa60` | Wired USB `1d57:fa55` | Desktop integration |
| :--- | :--- | :--- | :--- |
| **Windows 10/11** | Battery percentage via `hidapi` | Charging status only | Qt system tray, per-user startup setting, and prebuilt 64-bit installer |
| **Linux** | Battery percentage via `hidraw` with device permissions | Charging status only | Qt system tray where available, dashboard on launch otherwise, and XDG autostart |
| **macOS** | Unverified | Unverified | No macOS package or CI coverage |

The HID report format is based on the [Attack Shark X11 driver reverse-engineering project](https://github.com/HarukaYamamoto0/attack-shark-x11-driver).

---

### Quick Start & Installation

#### Prebuilt Windows Installer

Download **`AttackSharkX11-Setup-1.1.1.exe`** from [GitHub Releases](https://github.com/tonythewizard/attack-shark-x11-battery/releases/latest) and run it. The installer includes Python and Qt, adds a Start Menu entry, and offers a desktop shortcut and optional launch at startup. The release includes a companion `.sha256` file.

#### Run from Source

The package requires **Python 3.10 or later**. The Windows installer build uses **Python 3.12**. Run the following commands from the repository root.

**Linux**

Install the Qt runtime packages for your distribution. On Debian or Ubuntu:

```bash
sudo apt install python3 python3-venv libegl1 libgl1 libxkbcommon-x11-0 libxcb-cursor0
python3 -m venv .venv
source .venv/bin/activate
python -m pip install .
attack-shark-x11
```

For application-menu integration, run the [Linux installer](scripts/install_linux.sh), then install the runtime dependencies into its managed environment:

```bash
./scripts/install_linux.sh
"${XDG_DATA_HOME:-$HOME/.local/share}/AttackSharkX11/venv/bin/python" -m pip install -r requirements.txt
```

The [Linux uninstaller](scripts/uninstall_linux.sh) removes the launcher, autostart entry, and local application data.

**Windows PowerShell**

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe asx11_battery.py
```

#### Linux HID Permissions

If diagnostics report **HID access: FAILED**, install the bundled [udev rule](packaging/linux/70-attack-shark-x11.rules), then unplug and reconnect the receiver.

```bash
sudo ./scripts/install_udev.sh
attack-shark-x11 --check
```

The rule applies `uaccess` to the receiver’s hidraw and USB device nodes for the active desktop session.

#### CLI Options

Use `python asx11_battery.py --help` from the checkout with your virtual environment’s Python.

| Option | Behavior |
| :--- | :--- |
| `--once` | Reads one wireless battery report, records the sample, and exits. |
| `--json` | Outputs a successful `--once` reading as a JSON object with a `percentage` field. |
| `--timeout SECONDS` | Sets the report wait for `--once`. Defaults to 8 seconds. |
| `--watch` | Streams battery readings and connection states to the console. |
| `--check` | Reports dependencies, HID backend, device detection and access, and local data paths. |
| `--debug` | Starts the GUI with console diagnostics. |
| `--threshold PERCENT` | Sets the GUI’s **Low battery** status threshold. Defaults to 20%. |
| `--make-ico PATH`, `--make-png PATH` | Writes the shark-fin icon in the selected format and exits. |

The app stores `history.csv`, `settings.json`, and `error.log` under `%LOCALAPPDATA%\AttackSharkX11` on Windows and `${XDG_DATA_HOME:-$HOME/.local/share}/AttackSharkX11` on Linux.

#### Run Tests & Build the Windows Installer

With the virtual environment active, install the development dependencies and run the test suite. CI runs the same suite on Windows and Linux with Python 3.10 and 3.12.

```bash
python -m pip install -r requirements-dev.txt
python -m pytest
```

On 64-bit Windows with Python 3.12 and Inno Setup 6, run the [Windows build script](scripts/build_windows.ps1) from PowerShell:

```powershell
./scripts/build_windows.ps1
```

The script generates the icon assets, runs the tests, bundles the app with PyInstaller, and writes the installer to `dist/installer/AttackSharkX11-Setup-1.1.1.exe`. The [release workflow](.github/workflows/build-release.yml) uploads the installer and checksum as workflow artifacts and publishes both to the matching GitHub Release on a `v*` tag build.

---

### License

[MIT License](LICENSE)

Copyright (c) 2026 Antonio (github.com/tonythewizard)
