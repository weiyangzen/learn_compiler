# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-medion-x10-or2x.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-medion-x10-or2x.c`
- Purpose: RF keymap for Medion X10 OR22/OR24 remotes with an MCE button.
- Important symbols: `medion_x10_or2x[]`, `medion_x10_or2x_map`, `RC_PROTO_OTHER`, `RC_MAP_MEDION_X10_OR2X`.
- Dependencies/integration: RC-core registration for X10 RF remotes.
- Risks/study notes: more media-center-oriented than the older X10 map; uses `KEY_MEDIA` for the Windows MCE button, which is a policy choice worth remembering.
