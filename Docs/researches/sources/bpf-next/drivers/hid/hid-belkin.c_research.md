# Research: sources/bpf-next/drivers/hid/hid-belkin.c

Source group: `group-001857-5fabc1ce81d8`
Grouped report: `Docs/researches/groups/group-001857-5fabc1ce81d8_research.md`

## `sources/bpf-next/drivers/hid/hid-belkin.c`
- Purpose: Small quirk driver for Belkin/Labtec devices, mainly forcing `hiddev` on one KVM device and remapping a few wireless-keyboard consumer usages.
- Important symbols/config: local quirk bits `BELKIN_HIDDEV` and `BELKIN_WKBD`; `belkin_input_mapping` maps usages `0x03a`..`0x03c` to `KEY_SOUND`, `KEY_CAMERA`, `KEY_DOCUMENTS`.
- Dependencies: HID core generic parse/start; optional `HID_CONNECT_HIDDEV_FORCE`.
- Integration role: `probe` stores `driver_data` as drvdata, parses, and starts with an adjusted connect mask; input mapping only activates for consumer-page usages on the Labtec keyboard entry.
- Risks/study notes: drvdata is just an integer cast through a pointer, so this file assumes no structured per-device state is needed; otherwise straightforward.
