# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-it913x-v1.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-it913x-v1.c`
- Purpose: combined NECX keymap for “ITE Generic remotes Version 1”, covering at least two remote types.
- Important symbols: `it913x_v1_rc[]`, `it913x_v1_map`, `RC_PROTO_NECX`, `RC_MAP_IT913X_V1`.
- Dependencies/integration: RC-core keymap aggregating full extended NECX scancodes for multiple form factors.
- Risks/study notes: mixed remote types in one table increase overlap/debug risk; comments clearly delimit “Type 1” and “Type 2”, which matters when tracing a specific handset.
