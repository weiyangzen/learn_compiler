# Research: sources/bpf-next/drivers/hid/hid-gaff.c

Source group: `group-001859-39c4a38d3978`
Grouped report: `Docs/researches/groups/group-001859-39c4a38d3978_research.md`

## `sources/bpf-next/drivers/hid/hid-gaff.c`
Purpose: optional force-feedback support for GreenAsia PID `0x0012` game controllers.

- Important symbols/config: built only when `CONFIG_GREENASIA_FF`; `struct gaff_device` stores the chosen HID output report; `hid_gaff_play()` maps Linux rumble magnitudes into two motor bytes and emits two output reports.
- Dependencies: HID output report list inspection, input FF memless API, device IDs from `hid-ids.h`.
- Integration role: `ga_probe()` parses HID, starts hardware without generic FF, then `gaff_init()` finds the first input device and first output report and registers `FF_RUMBLE`.
- Risks: initialization ignores `gaff_init()` failure in `ga_probe()`; assumes output report layout/field count is stable and the first output report is the rumble one; no explicit remove/cleanup path beyond dev lifetime.
- Study notes: minimal pattern for bolting memless FF onto an otherwise standard HID gamepad.
