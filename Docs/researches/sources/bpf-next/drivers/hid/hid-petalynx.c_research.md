# Research: sources/bpf-next/drivers/hid/hid-petalynx.c

Source group: `group-001864-fe1ccf4886d6`
Grouped report: `Docs/researches/groups/group-001864-fe1ccf4886d6_research.md`

## `sources/bpf-next/drivers/hid/hid-petalynx.c`
- Purpose: quirk driver for Petalynx “special” devices, especially the Maxter Remote; fixes a descriptor bug and remaps vendor/consumer usages to Linux keycodes.
- Important symbols/config: `pl_report_fixup()` patches low consumer-page maximum values; `pl_input_mapping()` maps vendor-page color/text keys and consumer-page next/back keys with `hid_map_usage_clear`; `pl_probe()` forces `HID_QUIRK_NOGET`.
- Dependencies/integration: standard HID driver with custom `report_fixup`, `input_mapping`, and `probe`; uses `HID_CONNECT_DEFAULT`.
- Risks/study notes: fixup is again offset-signature based and specific to one descriptor layout. `HID_QUIRK_NOGET` changes core behavior for all matched devices, so this file assumes GET_REPORT is unsafe/unnecessary.
