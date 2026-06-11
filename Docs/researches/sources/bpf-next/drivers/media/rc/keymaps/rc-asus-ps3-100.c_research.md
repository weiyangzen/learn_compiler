# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-asus-ps3-100.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-asus-ps3-100.c`
- Purpose: keymap for the Asus My Cinema PS3-100 remote.
- Important symbols: `asus_ps3_100[]`, `asus_ps3_100_map`, `RC_PROTO_RC5`, `RC_MAP_ASUS_PS3_100`.
- Dependencies/integration: standard RC-core registration module.
- Risks/study notes: formatting is sloppy but syntactically straightforward; button semantics reuse many of the PC-39 codes, so this is effectively a variant-specific RC5 map.
