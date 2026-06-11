# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-asus-pc39.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-asus-pc39.c`
- Purpose: keymap for Asus PC-39 remotes bundled with certain Asus capture cards.
- Important symbols: `asus_pc39[]`, `asus_pc39_map`, `RC_PROTO_RC5`, `RC_MAP_ASUS_PC39`.
- Dependencies/integration: RC5 scancode table for RC-core.
- Risks/study notes: comments describe alternate button labels; several multimedia functions are mapped onto generic keys like `KEY_HOME`, `KEY_PVR`, `KEY_DVD`, which matters when tracing userspace behavior.
