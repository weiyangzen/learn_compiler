# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-medion-x10.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-medion-x10.c`
- Purpose: baseline Medion X10 RF remote keymap.
- Important symbols: `medion_x10[]`, `medion_x10_map`, `RC_PROTO_OTHER`, `RC_MAP_MEDION_X10`.
- Dependencies/integration: RC-core map module for X10 RF devices.
- Risks/study notes: strongly PC/media-app oriented key assignments (`KEY_DIRECTORY`, `KEY_KEYBOARD`, `KEY_EDIT`, `KEY_SWITCHVIDEOMODE`), so it behaves less like a set-top-box remote and more like an application controller.
