# Research: sources/bpf-next/drivers/platform/x86/lenovo/thinkpad_acpi.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/platform/x86/lenovo/thinkpad_acpi.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/platform/x86/lenovo/thinkpad_acpi.c/chunk-4f91b77b2797-00001-of-00002_research.md` |
| 2 | 262144-322839 | `Docs/researches/chunks/sources/bpf-next/drivers/platform/x86/lenovo/thinkpad_acpi.c/chunk-4f91b77b2797-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-4f91b77b2797-00001-of-00002`

## `sources/bpf-next/drivers/platform/x86/lenovo/thinkpad_acpi.c`

This chunk is the first large portion of the Linux `thinkpad_acpi` platform driver. It exposes ThinkPad firmware/EC features through ACPI, input, rfkill, LEDs, hwmon, backlight, ALSA controls, procfs, and sysfs. The visible code covers core driver scaffolding plus many subdrivers: hotkeys, radios, video switching, keyboard/ThinkLight LEDs, CMOS commands, thermal sensors, brightness, volume, fan, mute LEDs, and the beginning of battery charge control.

Important symbols and configuration gates:
- Driver identity/version: `TPACPI_VERSION`, `TPACPI_SYSFS_VERSION`, `TPACPI_NAME`, `TPACPI_DRVR_NAME`.
- Global capability state: `tp_features`, `tp_warned`, `thinkpad_id`, `tpacpi_lifecycle`.
- Core subdriver model: `struct ibm_struct`, `struct ibm_init_struct`, `struct tp_acpi_drv_struct`.
- ACPI helper layer: `acpi_evalf()`, `TPACPI_HANDLE()`, `TPACPI_ACPIHANDLE_INIT()`, `drv_acpi_handle_init()`.
- Optional feature gates: `CONFIG_THINKPAD_ACPI_DEBUG`, `CONFIG_THINKPAD_ACPI_DEBUGFACILITIES`, `CONFIG_THINKPAD_ACPI_HOTKEY_POLL`, `CONFIG_THINKPAD_ACPI_VIDEO`, `CONFIG_THINKPAD_ACPI_ALSA_SUPPORT`, `CONFIG_THINKPAD_ACPI_UNSAFE_LEDS`.
- Major firmware interfaces: `HKEY`, `CMOS/UCMS`, `ECRD/ECWR`, `GBDC/SBDC`, `GWAN/SWAN`, `GUWB/SUWB`, `MLCG/MLCS`, `GMMS/MHKG`, `MHK*`, `BCTG/BCCS/BCSG/BCSS`, `FANG/FANW/GFAN/SFAN/FANS`.

Dependencies are broad kernel subsystems: ACPI core, EC access, DMI/PCI quirks, input sparse keymap, rfkill, LED class, hwmon/sysfs, backlight, procfs/seq_file, platform devices, power_supply, ALSA controls, workqueues/kthreads, and `../dual_accel_detect.h`. This file acts as an integration hub: firmware-specific ACPI/EC calls are normalized into standard kernel APIs, while older ABI surfaces remain through procfs and deprecated sysfs attributes.

The hotkey subdriver is central. It discovers `HKEY`, builds IBM/Lenovo sparse keymaps, manages firmware event masks, sends input events, optionally polls NVRAM for older hotkeys, and dispatches HKEY event ranges for wakeup, dock, tablet, thermal, rfkill, and trackpoint doubletap events. Compatibility is explicit: event-to-scancode translation preserves old userspace mappings, while unknown raw hotkeys are intentionally not sent as ACPI netlink events unless known.

Radio control uses a shared `tpacpi_rfk` abstraction for Bluetooth, WWAN, and UWB. Each radio has ACPI get/set methods and registers rfkill devices. The hardware wireless switch `WLSW` is treated as a global hardware block. Legacy procfs/sysfs radio enable attributes remain but warn as deprecated.

Thermal, brightness, volume, and fan code are highly firmware-dependent. Thermal supports ACPI `TMPx`, EC register modes, and non-standard EC address quirks. Brightness chooses between native ThinkPad control and standard ACPI video backlight, with safety checks around unknown firmware. Volume uses ALSA when enabled, can force Lenovo “software mute” mode, and carefully checkpoints EC state to NVRAM. Fan support has multiple read/write modes, watchdog recovery, second-fan quirks, non-standard EC RPM handling, and conservative resume behavior that avoids lowering fan speed.

Risks and sharp edges:
- `acpi_evalf()` is a compact varargs wrapper; wrong format strings or method expectations can fail at runtime and are hard to type-check.
- Many paths depend on firmware quirks and model tables; incorrect BIOS/EC matching can expose unsafe controls or hide working hardware.
- EC register writes for brightness, volume, fan, and LEDs can affect hardware state directly; several comments note firmware bugs and possible unsafe behavior.
- Legacy procfs/sysfs ABI parsing uses string command parsing with `strsep`, `sscanf`, and prefix checks; compatibility is prioritized over strict modern API shape.
- Concurrency relies on per-feature mutexes plus lifecycle checks. Hotkey polling, fan watchdog work, suspend/resume, and input/rfkill updates require careful ordering.
- The battery charge-control implementation is only partially visible and is truncated during attribute declaration, so its registration and full integration cannot be assessed from this chunk.

Study notes:
- Start with `struct ibm_struct`: each subdriver supplies `read/write/init/exit/suspend/resume/shutdown` hooks and optional ACPI notification handling.
- Track feature discovery through `tp_features`; most sysfs visibility and subdriver enablement depends on those bits.
- Treat `hotkey_driver_mask`, `hotkey_user_mask`, `hotkey_acpi_mask`, and `hotkey_source_mask` as the core event-routing state.
- For hardware-facing behavior, follow mode enums first: `thermal_access_mode`, `tpacpi_brightness_access_mode`, `tpacpi_volume_access_mode`, `fan_status_access_mode`, and `fan_control_access_mode`.
- Quirk tables are not decorative; they encode required safety and compatibility decisions for real firmware variants.

### Chunk 2: `chunk-4f91b77b2797-00002-of-00002`

## `sources/bpf-next/drivers/platform/x86/lenovo/thinkpad_acpi.c`

This chunk covers the later subdrivers and module infrastructure for `thinkpad_acpi`: battery sysfs hooks, PrivacyGuard LCD shadow control, proximity/lap/palm sensors, DYTC platform profiles, keyboard language selection, DPRC antenna reporting, auxiliary MAC reporting, hardware damage detection, platform device registration, event dispatch, probing, module parameters, and module init/exit.

Important symbols and configuration:
- Battery integration registers an `acpi_battery_hook` named `"ThinkPad Battery Extension"` and adds charge threshold/behavior sysfs groups to ACPI battery devices.
- `lcdshadow_*` implements Lenovo PrivacyGuard via ACPI methods `GSSS` and `SSSS`, exposing DRM privacy screen operations and `/proc` read/write support.
- DYTC sensor/profile support centers on `dytc_command()`, `dytc_profile_set()`, `dytc_profile_refresh()`, and `tpacpi_dytc_profile_init()`.
- `platform_profile_register()` exposes low-power, balanced, and performance modes using MMC or PSC DYTC capabilities.
- `keyboard_lang_data[]`, `get_keyboard_lang()`, and `set_keyboard_lang_command()` expose a sysfs `keyboard_lang` selector backed by ACPI `GSKL`/`SSKL`.
- `dprc_command()` exposes WWAN antenna type through ACPI `DPRC`.
- `auxmac_init()` reads ACPI object `\MACA` and publishes a read-only `auxmac` string.
- `hwdd_command()` and `display_damage()` implement Lenovo hardware damage detection sysfs attributes.
- `ibms_init[]` is the visible subdriver registry; order matters because `tpacpi_pdriver_probe()` initializes each entry sequentially and unwinds with `tpacpi_subdrivers_release()` on failure.
- Module parameters include `experimental`, `debug`, `force_load`, fan/brightness/volume options, procfs command simulation params, debug emulation params, and `profile_force`.

Dependencies and integration role:
- Heavy integration with kernel ACPI helpers: `acpi_get_handle()`, `acpi_evalf()`, `acpi_evaluate_object()`, DMI probing, and ACPI notify dispatch.
- Exposes kernel user interfaces through sysfs attribute groups, procfs entries, hwmon registration, platform profile, input events, DRM privacy screen, and power-supply battery hooks.
- HKEY events are centralized in `tpacpi_driver_event()`, which fans out to brightness, volume, keyboard light, adaptive keyboard, thermal/DYTC, PrivacyGuard, AMT, camera shutter, double-tap, and profile cycling handlers.
- Platform lifecycle is managed through `platform_device_register_simple()`, `platform_driver_probe()`, `platform_create_bundle()`, devm cleanup actions, and module init/exit functions.

Risks and edge cases:
- Many features depend on firmware-specific ACPI methods and bit layouts; unsupported methods usually return `-ENODEV`, while malformed/evaluation failures return `-EIO`.
- DYTC handling is stateful and concurrency-sensitive: `dytc_mutex`, `dytc_ignore_event`, CQL disable/restore logic, and AMT toggling must remain consistent.
- `dytc_cql_command()` temporarily disables CQL and attempts to restore it; restore failure can mask command behavior and leave firmware state changed.
- `tpacpi_hwdd_init()` treats `!(output & HWDD_NOT_SUPPORTED)` as unsupported; the naming is counterintuitive and should be studied carefully before changes.
- `auxmac_init()` assumes a fixed ACPI string format and validates marker positions before copying.
- `ibm_init()` treats positive returns and `-ENODEV` from subdriver init as “feature unavailable,” not fatal; other negative errors abort initialization.
- Event handlers call into several optional global subsystems, so null checks and feature flags are important.

Study notes:
- This file uses a subdriver pattern: each feature has init/exit/read/write hooks in an `ibm_struct`, then participates in common init, procfs, ACPI notify, and teardown logic.
- Capability probing is intentionally permissive: missing optional firmware features usually hide sysfs attributes instead of failing the whole module.
- The visible sysfs groups are aggregated into `tpacpi_groups`, while hwmon-specific groups are separated into `tpacpi_hwmon_groups`.
- Module initialization first validates ThinkPad identity and EC availability, then creates procfs/workqueue/platform devices, then initializes subdrivers through platform probe.
- For ABI study, focus on sysfs attribute names, proc command behavior, module parameters, and platform profile semantics, since those are externally visible contracts.
