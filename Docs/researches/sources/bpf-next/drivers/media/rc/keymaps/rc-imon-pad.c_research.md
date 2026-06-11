# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-imon-pad.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-imon-pad.c`
- Purpose: iMON PAD / Antec Veris RM-200 keymap using `RC_PROTO_IMON`.
- Important symbols: `imon_pad[]`, `imon_pad_map`, `RC_PROTO_IMON`, `RC_MAP_IMON_PAD`.
- Dependencies/integration: RC-core map for SoundGraph-specific protocol values, including mouse buttons and keyboard-like scancodes.
- Risks/study notes: heavy duplication across receiver variants is intentional; this is a mixed remote-and-pointer map, not a pure media key table.
