# Research: sources/bpf-next/drivers/hid/hid-ite.c

Source group: `group-001860-eb86d6ddcf71`
Grouped report: `Docs/researches/groups/group-001860-eb86d6ddcf71_research.md`

## `sources/bpf-next/drivers/hid/hid-ite.c`
- Purpose: narrow quirk driver for specific ITE keyboard-controller based devices, mainly Acer detachable docks and an ITE8595 rfkill button case.
- Important symbols: `QUIRK_TOUCHPAD_ON_OFF_REPORT`; `ite_report_fixup()` patches specific descriptor bytes from `0x81 0x02` to `HID_MAIN_ITEM_RELATIVE`; `ite_input_mapping()` remaps vendor page `0x00880078/79` to `KEY_F22/F23`; `ite_event()` synthesizes `KEY_RFKILL` press/release on reports that always carry value `0`.
- Dependencies: HID core parsing/startup, generic `hidinput` mapping infrastructure, Linux input event helpers, and IDs from `hid-ids.h`.
- Integration role: sits above generic `hid-input.c`, fixing descriptors before parse and intercepting only a few usages/events while leaving normal HID mapping untouched.
- Risks: descriptor patching uses fixed report sizes and byte offsets, so firmware variants can bypass or break the fix; vendor-page usage constants are hardcoded and undocumented here.
