# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-dvico-mce.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-dvico-mce.c`
- Purpose: NEC keymap for DViCO MCE-style remotes imported from `cxusb.c`.
- Important symbols: `rc_map_dvico_mce_table[]`, `dvico_mce_map`, `RC_PROTO_NEC`, `RC_MAP_DVICO_MCE`.
- Dependencies/integration: RC-core keymap module.
- Risks/study notes: includes both `KEY_POWER2` and `KEY_POWER`, plus Windows/start-style keys, showing typical media-center remote dual semantics.
