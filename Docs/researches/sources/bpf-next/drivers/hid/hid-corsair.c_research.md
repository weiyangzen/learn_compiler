# Research: sources/bpf-next/drivers/hid/hid-corsair.c

Source group: `group-001857-5fabc1ce81d8`
Grouped report: `Docs/researches/groups/group-001857-5fabc1ce81d8_research.md`

## `sources/bpf-next/drivers/hid/hid-corsair.c`
- Purpose: Mixed Corsair driver covering K90/K70-class keyboard extras and report-fixup for certain Corsair mice.
- Important symbols/config: quirk bits `CORSAIR_USE_K90_MACRO` and `_BACKLIGHT`; configurable module-param key maps for G-keys, record keys, and profile keys; K90 USB vendor requests like `K90_REQUEST_BRIGHTNESS`, `K90_REQUEST_MACRO_MODE`, `K90_REQUEST_STATUS`, `K90_REQUEST_PROFILE`.
- Dependencies: HID core plus USB control transfers and LED class devices; macros and sysfs only apply on interface 0; mouse fixup depends on exact broken descriptor offsets for GLAIVE/Scimitar.
- Integration role: `probe` parses/starts, then optionally registers K90 record/backlight LEDs and sysfs attributes for macro mode/current profile; `input_mapping` translates vendor keyboard usages to Linux keycodes; `event` mirrors macro-record start/stop into the record LED cache.
- Risks/study notes: keyboard extras use manual allocations/unregistrations instead of devm; `event` only updates cached LED brightness, actual device sync happens through work items or sysfs-triggered changes; mouse report fixup is independent of the keyboard feature path.
