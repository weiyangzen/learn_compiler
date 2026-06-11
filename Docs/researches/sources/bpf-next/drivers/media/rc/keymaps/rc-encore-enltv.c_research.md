# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-encore-enltv.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-encore-enltv.c`
- Purpose: keymap for black/white Encore ENLTV-FM remotes.
- Important symbols: `encore_enltv[]`, `encore_enltv_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_ENCORE_ENLTV`.
- Dependencies/integration: RC-core map module.
- Risks/study notes: comments note the physical power button “does nothing” despite sending data, a useful hardware quirk; several DVD-mode and TV-mode meanings are multiplexed into one table.
