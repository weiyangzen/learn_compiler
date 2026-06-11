# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-evga-indtube.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-evga-indtube.c`
- Purpose: keymap for EVGA inDtube remotes.
- Important symbols: `evga_indtube[]`, `evga_indtube_map`, `RC_PROTO_UNKNOWN`, `RC_MAP_EVGA_INDTUBE`.
- Dependencies/integration: RC-core map module.
- Risks/study notes: very small transport-oriented map; limited button count means much of device behavior must come from other UI layers.
