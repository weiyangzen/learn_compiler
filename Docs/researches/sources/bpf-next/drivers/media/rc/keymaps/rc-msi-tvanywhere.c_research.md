# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-msi-tvanywhere.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-msi-tvanywhere.c`
- Purpose: keymap for MSI TV@nywhere MASTER remotes.
- Important symbols: `msi_tvanywhere[]`, `msi_tvanywhere_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_MSI_TVANYWHERE`.
- Dependencies/integration: standard RC-core map.
- Risks/study notes: sparse table with nonstandard semantics like `KEY_FN`, `KEY_TIME`, `KEY_MEDIA`, `KEY_SLOW`; dependent software likely expects tuner-specific bindings.
