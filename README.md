# DirectX_Repair
DirectX Repair Offical Repo

> DirectX Repair is a system-level utility that is easy to use. This is a **portable edition**: no installation is required; just run it directly.

---

## Table of Contents

- [Purpose and Scope](#purpose-and-scope)
- [Security and Trustworthiness](#security-and-trustworthiness)
- [One-Click Design](#one-click-design)
- [Supported Operating Systems](#supported-operating-systems)
- [Editions and Extension Packages](#editions-and-extension-packages)
- [Core Architecture](#core-architecture)
- [C++ Component Repair](#c-component-repair)
- [Window Styles](#window-styles)
- [Command-Line Operation](#command-line-operation)
- [Advanced Filter](#advanced-filter)
- [Logging](#logging)
- [The Options Dialog](#the-options-dialog)
- [Feedback Tool](#feedback-tool)
- [Updater](#updater)
- [System Requirements](#system-requirements)
- [Official Resources and Contact](#official-resources-and-contact)

---

## Purpose and Scope

Its main purpose is to **check the current DirectX status and repair any problems found**. It is designed primarily for the **0xc000007b error** and can resolve it effectively.

The program includes the latest DirectX redistributable (**Jun2010**), and all DX files are digitally signed by Microsoft, making the program secure and reliable. The main program and the updater are also digitally signed; when launched, they display a blue UAC prompt, reducing the risk of tampering.

## One-Click Design

The program is designed for ordinary users with a one-click approach. After you click **"Scan and Repair"** on the main window, it automatically completes verification, detection, downloading, repair, and registration without user intervention, greatly reducing the difficulty of use.

During routine repair, it also checks the **DirectX acceleration status** and notifies the user if an exception is found.

## Supported Operating Systems

The program supports multiple operating systems, including:

- Windows XP
- Windows Vista
- Windows 7
- Windows 8
- Windows 8.1
- Windows 8.1 Update
- Windows 10
- Windows 11

It is compatible with both **32-bit and 64-bit** systems. It automatically adjusts its task mode according to the operating system version and architecture; no manual configuration is required.

## Editions and Extension Packages

Version 4.5 is available in three editions:

| Edition            | Capabilities                                                                                                       |
| ------------------ | ------------------------------------------------------------------------------------------------------------------ |
| **Standard**       | Repairs DirectX.                                                                                                   |
| **Enhanced**       | Repairs DirectX, and additionally repairs **C++ components**.                                                      |
| **Online Edition** | Same functions as the Standard Edition, but the required data packages are downloaded automatically during repair. |

The main executable is identical across editions; the difference lies in the **data packages** supplied. Therefore, the Standard and Online editions can be converted to the Enhanced Edition by adding the extension packages.

Since **V3.5**, extension support has been built in:

1. Open **"Options"** from the **"Tools"** menu.
2. Go to the **"Extension"** tab.
3. Click **"Start"**.

An Internet connection is required. The new data packages take effect automatically after a successful extension. The time required depends on network speed: it may take only a few seconds or several minutes.

If extension fails, click the **lock icon in the upper-left corner** of the Extension page to switch to an encrypted connection; this largely avoids connection failures caused by firewalls or other factors. The data package download service has also been optimized for faster downloads.

For the Enhanced Edition, the program automatically selects a matching C++ data package:

- **Windows 8.1 and earlier** — use the **v14.4x** package.
- **Windows 10 and later** — use **v14.5x and subsequent versions**.

You can switch between the latest and compatible C++ data packages for new and old systems under **"Options" > "Lab"**.

## Core Architecture

Since **V2.0**, the program has used a new underlying architecture with **asynchronous multithreading**, allowing detection, downloading, and repair to run separately without interfering with one another, making the process fast and responsive.

The self-verification method has been changed, so self-verification failures no longer occur when using a new version. This does not mean that self-verification has been removed; the security level remains the same as in previous versions.

## C++ Component Repair

The program can update system C++ components. Most software requires C++ runtime support, and C++ exceptions can also cause the 0xc000007b error, so the program updates C++ components as needed during detection and repair.

Since **V3.2**, it has used a new C++ extension package, which greatly improves the success rate for repairing industrial software.

> **Note:** C++ repair is available only in the Enhanced Edition. When the Standard or Online Edition detects an abnormal (but not missing) C++ component, it prompts the user to use the Enhanced Edition.

In addition to normal repair, the program supports **C++ Enhanced Repair**. If normal repair does not work, enable it in the Options dialog. The new logic handles stubborn abnormal files better and supports registry repair, reducing yellow exclamation marks after C++ items are repaired. Please use this function only when normal repair is ineffective.

## Window Styles

The program has two window styles:

- **Normal mode** — the default; suitable for most users.
- **Simple mode** — shows only the most basic content; repair starts automatically and the program exits 10 seconds after completion.

Simple mode makes repair simpler and faster, and also makes it easy for other software or games to embed the program for unattended quick repair.

To enable Simple mode, open **"Settings.ini"** in the program directory (create it if it does not exist), change **"FormStyle"** to **"Simple"**, and save the file.

## Command-Line Operation

The program supports command-line operation. When calling it from the command line, commands can be appended directly after the path.

There are seven types of commands:

1. Language
2. Window mode
3. Security level
4. Enhanced repair
5. C++ repair mode
6. DirectX acceleration
7. Copyright information

The program supports multiple languages, including **Spanish**, **Portuguese (Brazil)**, and **Turkish**. For specific command names, use `/help` or `/?`.

## Advanced Filter

The program has an **Advanced Filter** function. When enabled, users can choose which files to repair, avoiding unnecessary repair work.

Filtering can also be assisted by a file: create **"Filter.dat"** in the program directory and write **one file index per line**.

> This function is intended for advanced users and is available only in **normal window mode** (not in Simple mode).

## Logging

The program automatically records logs, saving each detection and repair result for troubleshooting. The new version also improves the log viewer to work in more computer environments and reduce errors.

## The Options Dialog

The **Options** dialog contains **six tabs**:

### General

Adjust basic program behavior, including log recording, security level control, and debug mode.

**"Enable debug mode when failed"** is now checked by default, making troubleshooting easier; only when debug mode is enabled will the program show detailed error information and prompt for manual repair when C++ repair fails.

### Advanced

Control the **C++ repair mode**. The default is **Intelligent mode**.

| Mode                        | Behavior                                                                                                                                                           |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Intelligent**             | The program prompts for repair when it detects a C++ problem and does not prompt otherwise.                                                                        |
| **Mandatory**               | The program always checks C++ even when C++ is normal or no C++ data package is available.                                                                         |
| **Unchecked by Default**    | Basically the same as Intelligent mode, except that the C++ repair option is unchecked by default and must be selected manually.                                   |
| **Don't Prompt Exceptions** | Applies only to the Standard and Online editions; after routine detection, the program no longer prompts about C++ exceptions that may cause the 0xc000007b error. |
| **Don't Detect**            | The program no longer checks C++ and performs only DirectX detection and repair.                                                                                   |

Two enhanced repair options are also available:

- **C++ Enhanced Repairing** — uses a new code design to improve the handling of stubborn abnormal files, greatly increase the success rate, and support registry repair, reducing yellow exclamation marks after repair.
- **API Sets Enhanced Repairing** — follows the detailed repair approach used for DirectX files and significantly improves cases where repair fails.

> Please enable these two enhanced repair functions only when normal repair is ineffective.

### Extension

Any edition can be extended to the Enhanced Edition.

### DX Version

You can modify the DirectX version information in the system.

### DX Acceleration

You can enable or disable DirectX acceleration. If the graphics card driver is abnormal (for example, not installed or too old), the program will show a prompt in the upper-right corner of this page.

### Lab

You can control:

- Whether to allow updating to the latest test version
- The data package update strategy after an update
- Switching C++ data packages for new and old systems

## Feedback Tool

The program includes a feedback tool. With the user's permission, it can send detection and repair results. Users can also communicate with the author through the feedback tool to troubleshoot problems together.

Feedback is voluntary and anonymous unless an email address is provided. The new version improves the feedback tool's logic so that it works in more environments.

## Updater

The program has a built-in updater. Click the corresponding button in the **"About"** dialog to upgrade to the latest version automatically. After upgrading, C++ data packages are updated according to the user's selected update strategy.

If the upgrade fails due to network or server issues, you can download the latest version manually from the official blog.


## System Requirements

The general edition is developed on **Microsoft .NET Framework 2.0**.

- **Windows 2000, Windows XP, and Windows 2003** users must first install **.NET Framework 2.0 or later** before running the program. For detailed download and installation information, see **"To Windows XP users.txt"**.
- **Windows Vista, Windows 7, Windows 8, Windows 10, Windows 11, and later** users can run the program directly.

## Official Resources and Contact

The official blog for DirectX Repair is available at:

- English: <https://www.zysoftware.top/DXR-global.html>
- Chinese: <https://www.zysoftware.top/post/9.html>

All updates and technical support are available there.

---

This release has been tested many times, but errors and bugs may still exist. Your understanding and corrections are appreciated. If you have any questions or suggestions, please email **zhangyue667#263.net** (replace # with @).

I look forward to hearing from you.

Finally, thank you again for your support!

```
zhangyue667#263.net
2026-11-26
```
