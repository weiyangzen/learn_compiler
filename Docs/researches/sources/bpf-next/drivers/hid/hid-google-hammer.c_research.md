# Research: sources/bpf-next/drivers/hid/hid-google-hammer.c

Source group: `group-001859-39c4a38d3978`
Grouped report: `Docs/researches/groups/group-001859-39c4a38d3978_research.md`

## `sources/bpf-next/drivers/hid/hid-google-hammer.c`
Purpose: composite driver for Google Hammer-family keyboards/bases, handling tablet-mode state, Vivaldi metadata, and optional keyboard backlight.

- Important symbols/config: global `cbas_ec` state combines Chrome EC base-attached state with HID “keyboard folded” state; `hammer_kbd_leds` wraps a `led_classdev`; `HID_USAGE_KBD_FOLDED` and `HID_AD_BRIGHTNESS` detect special HID capabilities.
- Dependencies: HID core, Chrome EC notifier protocol, platform driver for EC switch bridge, input switch events, LED class, Vivaldi helpers (`hid-vivaldi-common.h`), ACPI/OF matching.
- Integration role: there are effectively two coupled drivers. `cbas_ec_driver` exposes a tablet-mode switch input from EC events. `hammer_driver` handles HID devices, filters folded usage from normal mapping, feeds folded events into shared tablet-mode state, and optionally registers keyboard backlight control.
- Risks: shared global `cbas_ec` means only one registration path is supported and state spans devices; coordination between EC events and HID folded events is subtle; backlight path depends on output report/raw request fallback and PM state transitions.
- Study notes: the core idea is state fusion: EC tells “base attached”, HID tells “base folded”. The driver converts both into `SW_TABLET_MODE`.
