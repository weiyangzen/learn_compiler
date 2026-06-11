# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-d680-dmb.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-d680-dmb.c`
- Purpose: keymap imported from `cxusb.c` for D680 DMB remotes.
- Important symbols: `rc_map_d680_dmb_table[]`, `d680_dmb_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_D680_DMB`.
- Dependencies/integration: RC-core module using legacy protocol classification.
- Risks/study notes: several buttons are deliberately `KEY_UNKNOWN`, making this a partial map by design; useful when tracing unmapped hardware buttons.
