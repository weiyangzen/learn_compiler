# Research: sources/bpf-next/drivers/hid/hid-sunplus.c

Source group: `group-001866-4202dba8d694`
Grouped report: `Docs/researches/groups/group-001866-4202dba8d694_research.md`

## `sources/bpf-next/drivers/hid/hid-sunplus.c`
- Purpose: small Sunplus desktop quirk driver that fixes a broken report descriptor range and remaps two consumer usages to zoom keys.
- Key pieces: `sp_report_fixup()` patches descriptor bytes at offsets `104-111`, and `sp_input_mapping()` maps consumer usages `0x2003`/`0x2103` to `KEY_ZOOMIN`/`KEY_ZOOMOUT`.
- Dependencies/integration: standard HID fixup plus input-mapping hook for a single matched USB device.
- Risks/study notes: descriptor repair is offset/signature-based and narrow. The usage IDs are vendor/device-specific enough that this is best read as a targeted compatibility shim, not a general Sunplus policy.
