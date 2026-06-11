# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-ati-x10.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-ati-x10.c`
- Purpose: keymap for ATI X10 RF remotes, including intended button meanings from vendor docs.
- Important symbols: `ati_x10[]`, `ati_x10_map`, `RC_PROTO_OTHER`, `RC_MAP_ATI_X10`.
- Dependencies/integration: map-only module for non-IR/other-protocol scancodes passed through RC-core.
- Risks/study notes: comments explicitly discuss X11 keycode constraints and semantic compromises, so this file is partly policy, not just transcription; several keys A-F are treated as user-programmable.
