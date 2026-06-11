# Research: sources/bpf-next/drivers/hid/hid-icade.c

Source group: `group-001859-39c4a38d3978`
Grouped report: `Docs/researches/groups/group-001859-39c4a38d3978_research.md`

## `sources/bpf-next/drivers/hid/hid-icade.c`
Purpose: translates iCade Bluetooth keyboard scancodes into arcade-style directional/button events.

- Important symbols/config: static `icade_usage_table` maps keyboard HID usages to target keys/buttons and press/release semantics; `icade_event()` ignores the device’s fake key-up pattern and emits translated events.
- Dependencies: HID keyboard usage mapping, custom `event`, `input_mapping`, and `input_mapped` hooks.
- Integration role: `input_mapping()` only maps known translated keyboard usages; `event()` converts incoming key-downs into target button state changes; non-iCade usages are largely suppressed.
- Risks: translation table is fixed and limited to usage IDs `<= 29`; unknown usages are intentionally ignored, so device variants with different scancodes would not work.
- Study notes: the long comment documents how the table was generated from HID keyboard usage mappings; the driver is effectively a keyboard-to-gamepad translator.
