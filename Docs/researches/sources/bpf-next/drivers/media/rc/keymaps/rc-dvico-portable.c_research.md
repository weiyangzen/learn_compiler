# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-dvico-portable.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-dvico-portable.c`
- Purpose: NEC keymap for DViCO portable remotes.
- Important symbols: `rc_map_dvico_portable_table[]`, `dvico_portable_map`, `RC_PROTO_NEC`, `RC_MAP_DVICO_PORTABLE`.
- Dependencies/integration: standard RC-core module.
- Risks/study notes: contains explicit `KEY_UNKNOWN` entries (`INPUT`, `HD`), so some hardware functions remain intentionally unresolved.
