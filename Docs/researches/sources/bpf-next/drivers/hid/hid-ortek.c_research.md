# Research: sources/bpf-next/drivers/hid/hid-ortek.c

Source group: `group-001864-fe1ccf4886d6`
Grouped report: `Docs/researches/groups/group-001864-fe1ccf4886d6_research.md`

## `sources/bpf-next/drivers/hid/hid-ortek.c`
- Purpose: tiny quirk driver that patches malformed HID report descriptors for several Ortek-derived keyboards/presenters.
- Important symbols/config: `ortek_report_fixup()` rewrites a single `Logical Maximum` byte in two known descriptor layouts; device table covers Ortek PKB-1700/WKB-2000, iHome IMAC-A210S, and Skycable presenter.
- Dependencies/integration: pure HID `report_fixup` driver; no custom input/event handling beyond letting HID core parse the corrected descriptor.
- Risks/study notes: matching is byte-offset based (`rdesc[54]`, `rdesc[52]`), so it is intentionally brittle but narrowly scoped; any descriptor revision outside these exact layouts will bypass fixup.
