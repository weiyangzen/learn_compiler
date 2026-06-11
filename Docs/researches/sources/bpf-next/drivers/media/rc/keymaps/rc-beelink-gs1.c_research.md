# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-beelink-gs1.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-beelink-gs1.c`
- Purpose: Beelink GS1 NEC keymap.
- Important symbols: `beelink_gs1_table[]`, `beelink_gs1_map`, `RC_PROTO_NEC`, `RC_MAP_BEELINK_GS1`.
- Dependencies/integration: standard RC-core module.
- Risks/study notes: TV learn-mode keys are intentionally commented out, so this map only exposes the Android box side; helpful when studying what the kernel chooses not to model.
