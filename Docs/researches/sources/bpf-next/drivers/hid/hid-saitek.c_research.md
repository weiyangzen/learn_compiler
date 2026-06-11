# Research: sources/bpf-next/drivers/hid/hid-saitek.c

Source group: `group-001866-4202dba8d694`
Grouped report: `Docs/researches/groups/group-001866-4202dba8d694_research.md`

## `sources/bpf-next/drivers/hid/hid-saitek.c`
- Purpose: quirk driver for specific Saitek/Mad Catz devices, fixing a broken PS1000 descriptor and normalizing “mode” button behavior on R.A.T./M.M.O. mice.
- Key pieces: `struct saitek_sc { quirks, mode; }`, quirk bits `SAITEK_FIX_PS1000`, `SAITEK_RELEASE_MODE_RAT7`, `SAITEK_RELEASE_MODE_MMO7`, plus `saitek_report_fixup()`, `saitek_raw_event()`, `saitek_event()`.
- Dependencies/integration: standard HID probe path (`hid_parse`, `hid_hw_start`), device matching from `hid-ids.h`; `raw_event` edits incoming packets before generic HID/input handling, and `event` synthesizes an immediate release for the remapped mode button.
- Risks/study notes: behavior depends on exact descriptor sizes/byte offsets and exact raw packet lengths (`7`/`8`), so it is revision-fragile. The `mode` state machine is simple and worth tracing together with the `usage->code - BTN_MOUSE` checks.
