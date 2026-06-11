# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-lme2510.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-lme2510.c`
- Purpose: NEC keymap covering three LME2510 remote types in one module.
- Important symbols: `lme2510_rc[]`, `lme2510_map`, `RC_PROTO_NEC`, `RC_MAP_LME2510`; comments split Type 1/2/3.
- Dependencies/integration: aggregated RC-core keymap for multiple bundled remotes.
- Risks/study notes: one visible oddity is duplicate `KEY_PAUSE` semantics in Type 1 (`0xef12f906` and `0xef12fd02`); as with other merged tables, variant separation is logical, not structural.
