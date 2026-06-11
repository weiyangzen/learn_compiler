# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-leadtek-y04g0051.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-leadtek-y04g0051.c`
- Purpose: NEC keymap for LeadTek Y04G0051 remotes.
- Important symbols: `leadtek_y04g0051[]`, `leadtek_y04g0051_map`, `RC_PROTO_NEC`, `RC_MAP_LEADTEK_Y04G0051`.
- Dependencies/integration: RC-core registration.
- Risks/study notes: table contains duplicate-intent buttons (`KEY_OK` and `KEY_VIDEO` each appear twice for two physical buttons), which is fine but worth noting when testing UI flows.
