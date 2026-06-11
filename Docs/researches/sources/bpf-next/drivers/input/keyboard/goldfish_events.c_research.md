# Research: sources/bpf-next/drivers/input/keyboard/goldfish_events.c

Source group: `group-002018-5b1b54dc4d60`
Grouped report: `Docs/researches/groups/group-002018-5b1b54dc4d60_research.md`

## `sources/bpf-next/drivers/input/keyboard/goldfish_events.c`
- Purpose: generic Android Goldfish emulator event device driver that imports event capabilities and ABS parameters from MMIO “pages” and then forwards interrupt-fed triplets `(type, code, value)` to input core.
- Important symbols/config: page IDs `PAGE_NAME`, `PAGE_EVBITS`, `PAGE_ABSDATA`; `struct event_dev`; helpers `events_import_bits()` and `events_import_abs_params()`.
- Dependencies/integration: platform MMIO + IRQ resources, optional OF/ACPI match tables, and standard input registration.
- Risks: capability import trusts the device-exposed lengths and bitmap content; MMIO area is hardcoded to 4096 bytes; every IRQ is assumed to provide exactly one complete input event triple.
- Study notes: this is intentionally generic and device-driven; the keymap/device name comes from the emulated hardware, not a kernel-side table.
