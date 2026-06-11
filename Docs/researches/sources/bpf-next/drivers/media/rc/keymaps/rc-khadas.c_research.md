# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-khadas.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-khadas.c`
- Purpose: NEC keymap for Khadas VIM/EDGE SBC remotes.
- Important symbols: `khadas[]`, `khadas_map`, `RC_PROTO_NEC`, `RC_MAP_KHADAS`.
- Dependencies/integration: small Android/SBC-oriented RC-core map.
- Risks/study notes: `KEY_MUTE` is commented as mouse, meaning Linux semantic is only approximate; otherwise minimal and straightforward.
