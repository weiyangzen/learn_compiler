# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-avermedia-dvbt.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-avermedia-dvbt.c`
- Purpose: keymap for Avermedia DVB-T remotes.
- Important symbols: `avermedia_dvbt[]`, `avermedia_dvbt_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_AVERMEDIA_DVBT`.
- Dependencies/integration: standard RC-core map.
- Risks/study notes: comments show some buttons double as arrows and digits on the physical remote; this file chooses one Linux keycode per scancode, so alternate physical meanings are collapsed.
