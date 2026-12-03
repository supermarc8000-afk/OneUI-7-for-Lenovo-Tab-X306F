# One UI Experience for Lenovo Tab M10 HD 2nd Gen (TB-X306F)

A custom GSI build based on **LineageOS 19.1 (Android 12L)** specially tailored and tested for the **Lenovo Tab M10 HD 2nd Gen (TB-X306F / MediaTek Helio P22T)**, bringing the visual style, icons, and complete system sound package of modern One UI without breaking Wi-Fi or hardware compatibility.

## ✨ Features
* **Android 12L Base:** Built on LineageOS 19.1 (`arm64_ab`) for full compatibility with the Lenovo TB-X306F stock Android 11 vendor.
* **Working Hardware:** Wi-Fi, Bluetooth, audio, brightness, rotation, and PowerVR GE8320 GPU work smoothly out of the box.
* **Complete One UI / Galaxy S26 Ultra Sound Package:** Includes all system ringtones, notifications, alarms, and UI sounds (`alarms`, `notifications`, `ringtones`, `ui`).
* **One UI Look & Feel:** Pre-configured launcher and One UI icon pack for a clean, modern Samsung-style interface on a tablet screen.
* **Lightweight & Smooth:** Optimized for the 4GB RAM variant (also runs smoothly on 3GB).

## 📋 Requirements
* **Device:** Lenovo Tab M10 HD 2nd Gen (`TB-X306F`)
* **Base Firmware:** Stock Lenovo Android 11 firmware (recommended for working Wi-Fi)
* **Bootloader:** Unlocked
* **Tools:** PC with ADB & Fastboot drivers installed

## 🚀 Installation Instructions (via `fastbootd`)
> **Warning:** Flashing a custom GSI will wipe your user data. Back up your files and keep **Lenovo Rescue and Smart Assistant (RSA)** ready just in case.

1. Download the `.img.xz` (or `.img.gz`) file from the **Releases** section and extract the `.img` file.
2. Reboot your tablet into bootloader mode:
   ```bash
   adb reboot bootloader
   ```
3. Enter `fastbootd` mode:
   ```bash
   fastboot reboot fastboot
   ```
4. *(Optional, if needed for space)* Delete the `product` logical partition:
   ```bash
   fastboot delete-logical-partition product_a
   ```
5. Flash the system image:
   ```bash
   fastboot flash system your_rom_filename.img
   ```
6. Wipe user data and reboot:
   ```bash
   fastboot -w
   fastboot reboot
   ```

## 🙏 Credits & Acknowledgments
* **AndyYan** & **phhusson / TrebleDroid** for the LineageOS 19.1 GSI base.
* **Samsung** for the One UI / Galaxy S26 Ultra audio and visual assets.
