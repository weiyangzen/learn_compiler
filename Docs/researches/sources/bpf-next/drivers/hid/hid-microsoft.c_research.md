# Research: sources/bpf-next/drivers/hid/hid-microsoft.c

Source group: `group-001863-a91825a87fa8`
Grouped report: `Docs/researches/groups/group-001863-a91825a87fa8_research.md`

## `sources/bpf-next/drivers/hid/hid-microsoft.c`
- Purpose: quirk driver for assorted Microsoft devices, combining descriptor fixups, custom key mappings, event rewriting, and Bluetooth Xbox-style rumble.
- Important symbols: quirk bits (`MS_ERGONOMY`, `MS_PRESENTER`, `MS_RDESC`, `MS_SURFACE_DIAL`, `MS_QUIRK_FF`, etc.), `struct ms_data`, and `struct xb1s_ff_report` for Bluetooth controller rumble.
- Dependencies: HID core/input mapping callbacks, workqueues for asynchronous FF sending, and `hid-ids.h` device matching.
- Integration role: `ms_probe()` sets HID quirks before parse/start, `ms_report_fixup()` patches one descriptor, `ms_input_mapping()` / `ms_event()` rewrite vendor usages to Linux key events, and `ms_init_ff()` adds rumble to supported Bluetooth controllers.
- Behavior notes: ergonomics keyboards use Microsoft vendor usages for extra keypad/media behavior; Surface Dial ignores several axes/usages; FF uses report ID 3 with magnitudes scaled into a 0..100 range and sent from a worker.
- Risks: `ms_event()` uses a function-local `static unsigned int last_key`, so F14-F18 release tracking is shared across all devices; report fixup is byte-offset-specific; FF init failures are logged but non-fatal, which preserves basic input while silently dropping rumble.
- Study notes: read this as a classic HID quirk driver: descriptor fixup first, mapping overrides second, runtime event fixes third, optional device-specific output support last.
