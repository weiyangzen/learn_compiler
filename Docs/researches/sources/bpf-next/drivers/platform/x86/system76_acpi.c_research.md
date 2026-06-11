# Research: sources/bpf-next/drivers/platform/x86/system76_acpi.c

Source group: `group-003092-ca4cf6561089`
Grouped report: `Docs/researches/groups/group-003092-ca4cf6561089_research.md`

## `sources/bpf-next/drivers/platform/x86/system76_acpi.c`
- Purpose: System76 ACPI platform driver exposing airplane LED, keyboard backlight/colour control, hotkey notifications, hwmon fan/temp sensors, and battery charge thresholds on machines with ACPI HID `17761776`.
- Important symbols/configuration: `struct system76_data` holds ACPI device state, two `led_classdev`s, cached keyboard brightness/color, `input_dev`, open-EC capability flag, and ACPI package objects `NFAN`/`NTMP`; `enum kbled_type` distinguishes no keyboard LED, white-only, and RGB.
- ACPI access layer: `system76_get()`, `system76_get_index()`, `system76_get_object()`, and `system76_set()` wrap integer/object evaluation against methods like `INIT`, `FINI`, `GAPL/SAPL`, `GKBB/GKBL`, `SKBB/SKBL`, `SKBC`, `GFAN`, and `GTMP`.
- LED integration: airplane LED mirrors a binary ACPI switch; keyboard LED registration is dynamic based on `GKBK` or legacy method presence, with optional extra sysfs group `color`; hotkey helpers implement hardware sync, toggle, stepped brightness via `kb_levels[]`, and RGB cycling via `kb_colors[]`.
- Thermal/battery integration: when `NFAN` exists (`has_open_ec`), the driver loads ACPI package labels and registers a hwmon device using `thermal_ops`; it also registers an `acpi_battery_hook` that adds `charge_control_start_threshold`/`charge_control_end_threshold` sysfs files to `BAT0` by calling EC methods `GBCT`/`SBCT`.
- Event path: `system76_notify()` handles ACPI events `0x80`..`0x85` for keyboard light state changes and emits `KEY_SCREENLOCK` through a dedicated input device for event `0x85`.
- Dependencies: ACPI core, LED subsystem, input subsystem, hwmon, power_supply battery hooks, and EC handle access through `ec_get_handle()`.
- Risks/study notes: battery hook is global, not per-device; `system76_name()` uses `index <= obj->package.count` rather than strict `<`, which is worth double-checking; keyboard brightness is mostly cached in RAM and not re-read except on hotkey/hardware notifications.
