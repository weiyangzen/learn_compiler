# Research: sources/bpf-next/drivers/hid/hid-huawei.c

Source group: `group-001859-39c4a38d3978`
Grouped report: `Docs/researches/groups/group-001859-39c4a38d3978_research.md`

## `sources/bpf-next/drivers/hid/hid-huawei.c`
Purpose: report-descriptor replacement for Huawei CD30 keyboard.

- Important symbols/config: `huawei_cd30_kbd_rdesc_fixed` is a complete replacement descriptor; `huawei_report_fixup()` only applies it for product `USB_DEVICE_ID_HUAWEI_CD30KBD` on interface 1 when the current descriptor differs.
- Dependencies: USB interface numbering, HID report fixup, Huawei IDs from `hid-ids.h`.
- Integration role: descriptor-only quirk driver, no custom probe or event handling.
- Risks: matches only one product and one interface; replacement is all-or-nothing, so future firmware variants may need a different descriptor.
- Study notes: unlike many fixup drivers, this replaces the whole descriptor instead of patching selected bytes.
