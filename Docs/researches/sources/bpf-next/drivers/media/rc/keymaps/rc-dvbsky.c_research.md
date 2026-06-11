# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-dvbsky.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-dvbsky.c`
- Purpose: RC5 keymap for DVBSky remotes, using full RC5 codes.
- Important symbols: `rc5_dvbsky[]`, `rc5_dvbsky_map`, `RC_PROTO_RC5`, `RC_MAP_DVBSKY`.
- Dependencies/integration: standard RC-core module.
- Risks/study notes: comment notes the table contains complete RC5 codes, not just data bits; that matters if comparing against sources that show only command values.
