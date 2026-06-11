# Research: sources/bpf-next/drivers/hid/hid-pl.c

Source group: `group-001864-fe1ccf4886d6`
Grouped report: `Docs/researches/groups/group-001864-fe1ccf4886d6_research.md`

## `sources/bpf-next/drivers/hid/hid-pl.c`
- Purpose: force-feedback support for PantherLord/GreenAsia-derived gamepads/adapters.
- Important symbols/config: `plff_init()` inspects HID output report layout to support two known device formats: a single-field variant and a 4-field variant; `hid_plff_play()` scales `FF_RUMBLE` magnitudes into report field values using `plff->maxval` (`0x7f` or `0xff` for JESS2).
- Dependencies/integration: FF code is compiled only with `CONFIG_PANTHERLORD_FF`; probe optionally enables `HID_QUIRK_MULTI_INPUT`, starts HID without generic FF (`~HID_CONNECT_FF`), then installs memless FF handlers per `hid_input`.
- Risks/study notes: device support is based on report-shape heuristics rather than explicit IDs beyond the coarse table, so atypical clones may fail with `-ENODEV`. The driver writes directly into report field backing storage, so field ordering assumptions are ABI-critical.
