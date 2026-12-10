# SpecLab Wiki

Welcome to the official documentation for **SpecLab** (`v1.0.0.0`) — an offline-first Android hardware telemetry, RF signal analysis, and diagnostics suite built in **Kotlin & Java** for **Android 5.0 – 15+**.

## Quick Navigation
- **Overview & Architecture** — App structure and native Android APIs
- **Feature Modules** — Info, Tests, Tools, and Settings breakdown
- **Permissions Guide** — Why each permission is requested
- **Troubleshooting** — Common Android 13–15 RF, NFC, and biometric tips

## Feature Modules

### 1. Info Tab (Live Telemetry & Full Specs)
- **Overview**: Live radial CPU/RAM/Battery gauges, thermal readout, pinned live graph, and Battery Pro snapshot.
- **All Specs**: Complete 6-section hardware, OS, security, memory, display, radio, and environment readout with one-tap **Copy All** and **Export JSON**.
- **Deep Monitors**: Per-core CPU frequencies, GPU/OpenGL/Vulkan info, Thermal zones, Codecs & DRM, Storage, Camera lenses, USB/Audio, Sensors, Network, and Installed Apps.

### 2. Tests Tab (Hardware Diagnostics)
- **Display & Touch**: Dead pixel cycle, multi-touch, touch sampling rate (Hz), burn-in/ghosting, and brightness/PWM check.
- **Hardware Components**: Speaker sweep, live mic level, vibration motor, rear torch, interactive **Fingerprint / Biometric** tester (with `BiometricPrompt` + `FingerprintManager` fallback), audio outputs, and charging wattage check.
- **Benchmarks & Stress**: CPU single/multi-core, GPU compute, RAM bandwidth, Storage read/write, thermal throttling analyzer, and battery drain monitor.

### 3. Tools Tab (40+ Native Utilities)
- **Smart & Buyer Mode**: Phone Health Score, guided used-phone inspection, battery wear tracker, CSV sensor logger, and QR spec badge.
- **Detailed Speed Test**: Multi-stream download/upload throughput, ping, jitter, packet loss, DNS probes, and history.
- **NFC Tools**: Foreground-dispatch tag reader, NDEF writer, cloner, eraser, and read-only lock.
- **Audio Lab**: Live dB SPL sound meter with graph, 15s speaker water ejector, frequency tone generator (20 Hz–18 kHz), and audio routing inspector.
- **RF & Signal**: Async Wi-Fi channel analyzer, Dual-SIM 5G/LTE tower & `TelephonyCallback` signal monitor, LAN `/24` subnet scanner, and GNSS satellite skyplot.
- **Field Tools**: Magnetometer metal detector, 2-axis bullseye bubble level, full-screen macro camera loupe, and on-device scannable QR generator.
- **Power Tools**: APK extractor & SHA-256 cert inspector, Android engineering menu shortcuts, screen keep-awake timer, and USB-OTG device inspector.

### 4. Settings & Appearance
- 4 themes (**Neon Dark**, **AMOLED**, **Clean Light**, **Midnight**), 8 accent colors, switchable launcher icons, text scaling, and Privacy Safe Mode.

## Permissions Guide
| Permission | Used For |
| :--- | :--- |
| `ACCESS_FINE_LOCATION` / `NEARBY_WIFI_DEVICES` | Wi-Fi channel scanning, BLE RSSI scanner, GNSS skyplot, and Cell Tower IDs |
| `READ_PHONE_STATE` | 5G NR / 4G LTE radio generation and Dual-SIM subscription detection |
| `USE_BIOMETRIC` / `USE_FINGERPRINT` | Interactive fingerprint sensor hardware verification |
| `CAMERA` / `RECORD_AUDIO` | Camera macro loupe, torch control, mic test, and live dB sound meter |
| `NFC` | Reading, writing, cloning, and locking NFC tags |
| `SYSTEM_ALERT_WINDOW` | Optional floating FPS/CPU/Temp live overlay |

## Troubleshooting (Android 13–15)
- **Wi-Fi / Cell Tower / BLE shows empty**: Turn on both **Wi-Fi/Bluetooth** and **System Location (GPS)**, then tap **Grant All RF Perms** at the top of **Tools → RF & Signal**.
- **Fingerprint test says none enrolled**: Enroll at least one finger in Android **Settings → Security**, or use the **Open Fingerprint / Security Settings** button inside the test dialog.
- **Updating without data loss**: Install new builds signed with the same release keystore to upgrade in place while keeping settings and history intact.
