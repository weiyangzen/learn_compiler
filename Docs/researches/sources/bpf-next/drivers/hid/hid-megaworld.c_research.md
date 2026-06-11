# Research: sources/bpf-next/drivers/hid/hid-megaworld.c

Source group: `group-001863-a91825a87fa8`
Grouped report: `Docs/researches/groups/group-001863-a91825a87fa8_research.md`

## `sources/bpf-next/drivers/hid/hid-megaworld.c`
- Purpose: adds rumble/force-feedback support for Mega World controllers.
- Important symbols: `struct mwctrl_device` stores the chosen output report and pointers to “weak” and “strong” report fields; `mwctrl_play()` writes scaled magnitudes and sends `HID_REQ_SET_REPORT`.
- Dependencies: HID input integration and memless FF (`input_ff_create_memless`).
- Integration role: `mwctrl_probe()` starts generic HID input handling without `HID_CONNECT_FF`, then `mwctrl_init()` validates the output report layout and installs a custom FF handler on the first input device.
- Assumptions: four output fields must exist; field 0 is forced to `0x02`, field 1 is constant zero, fields 2/3 carry rumble strengths.
- Risks: only the first HID input is used; the driver is tightly coupled to a specific report layout and field ordering; no dynamic descriptor interpretation beyond minimal validation.
- Study notes: this is a minimal “augment generic input with one output report” driver, useful as a template for simple HID force-feedback support.
