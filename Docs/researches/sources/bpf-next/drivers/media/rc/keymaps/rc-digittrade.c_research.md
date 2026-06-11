# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-digittrade.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-digittrade.c`
- Purpose: NEC keymap for Digittrade DVB-T USB Stick remotes.
- Important symbols: `digittrade[]`, `digittrade_map`, `RC_PROTO_NEC`, `RC_MAP_DIGITTRADE`.
- Dependencies/integration: RC-core registration.
- Risks/study notes: straightforward table imported from another header; visible concern is only that several labels like “TIMESHIFT” are mapped to generalized Linux keys (`KEY_PLAYPAUSE`).
