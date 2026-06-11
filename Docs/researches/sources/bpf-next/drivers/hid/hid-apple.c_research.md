# Research: sources/bpf-next/drivers/hid/hid-apple.c

Source group: `group-001856-6145804197f6`
Grouped report: `Docs/researches/groups/group-001856-6145804197f6_research.md`

## `sources/bpf-next/drivers/hid/hid-apple.c`
Large Apple HID quirk driver covering keyboards, Mighty Mouse, battery-report descriptor fixes, keyboard backlight control, Magic Keyboard backlight, and Fn/media-key translation policy.

Important symbols/configuration:
- Module parameters drive runtime policy:
  - `fnmode` controls Fn/fkey behavior, with `3` meaning auto.
  - `iso_layout`, `swap_opt_cmd`, `swap_ctrl_cmd`, `swap_fn_leftctrl` alter key translation.
- Quirk bits in `APPLE_*` encode per-device behaviors: JIS report fixup, Fn handling, ISO tilde swap, wheel inversion, numlock emulation, battery descriptor fixup, backlight support, non-Apple defaults, and forced F-key disable.
- Translation tables (`apple_key_translation`) define model-specific remaps for Apple keyboards, Touch Bar models, ISO/JIS layouts, and modifier swaps.
- `struct apple_sc` stores device quirks, Fn state, numlock-emulation bitmap, periodic battery timer, and optional backlight state.
- Descriptor fixups in `apple_report_fixup()` patch hardcoded bytes/offsets for JIS keyboards and USB Magic Keyboard battery descriptors.
- `hidinput_apple_event()` is the core translation engine: applies modifier/layout swaps, computes effective `fnmode`, chooses a product-specific translation table, and injects remapped events with `MSC_SCAN`.
- Backlight support is split:
  - `apple_backlight_*` for older keyboard backlight control through raw reports.
  - `apple_magic_backlight_*` for Touch Bar/Magic-style feature reports exposed as LED class devices.
- Battery polling uses `apple_fetch_battery()` plus a 60-second timer.

Dependencies/integration:
- Integrates with HID input mapping, event interception, report-descriptor mutation, timers, LED subsystem, and HID battery support.
- `.input_mapping` explicitly maps vendor/custom usage `0x0003` to `KEY_FN`.
- `.input_mapped` rewrites Mighty Mouse wheel/button mapping.
- `.input_configured` can disable Fn handling if the device never exposed an Fn usage and tags name-matched third-party keyboards as “non-Apple”.
- Device table is extensive and product-ID-driven, with quirks encoded in `driver_data`.

Risks/study notes:
- A lot of behavior depends on exact product IDs and even device name prefixes; third-party compatibility is heuristic, not protocol-derived.
- `apple_report_fixup()` patches descriptors by fixed offsets and sizes, which is brittle if firmware descriptors change shape.
- `apple_backlight_init()` is called from probe but its return value is ignored; keyboard support can succeed silently without backlight registration.
- Auto `fnmode` is not purely hardware-based: it changes for “non-Apple” keyboards detected by string prefix.
- This file mixes several concerns; when studying it, separate keyboard remapping, descriptor fixups, battery polling, and backlight control paths.
