# Research: sources/bpf-next/drivers/hid/hid-holtek-mouse.c

Source group: `group-001859-39c4a38d3978`
Grouped report: `Docs/researches/groups/group-001859-39c4a38d3978_research.md`

## `sources/bpf-next/drivers/hid/hid-holtek-mouse.c`
Purpose: descriptor fixup driver for several Holtek-based gaming mice with invalidly huge consumer usage ranges.

- Important symbols/config: `holtek_mouse_report_fixup()` patches usage/logical maximum bytes from `0x7fff` to `0x2fff` at product-specific offsets, only on interface 1.
- Dependencies: USB interface numbering, HID parse/start path.
- Integration role: straightforward probe path after optional descriptor surgery.
- Risks: byte-offset matching is fragile and product-specific; if firmware layout changes, parsing can fail before fixup applies.
- Study notes: compare with `hid-holtek-kbd.c`; same vendor issue class, simpler remediation.
