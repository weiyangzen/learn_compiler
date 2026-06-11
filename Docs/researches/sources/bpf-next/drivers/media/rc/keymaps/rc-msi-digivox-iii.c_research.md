# Research: sources/bpf-next/drivers/media/rc/keymaps/rc-msi-digivox-iii.c

Source group: `group-002231-04eb94b51daf`
Grouped report: `Docs/researches/groups/group-002231-04eb94b51daf_research.md`

## `sources/bpf-next/drivers/media/rc/keymaps/rc-msi-digivox-iii.c`
- Purpose: NECX keymap for the MSI DIGIVOX mini III remote, noted as similar to Kworld 315U.
- Important symbols: `msi_digivox_iii[]`, `msi_digivox_iii_map`, `RC_PROTO_NECX`, `RC_MAP_MSI_DIGIVOX_III`.
- Dependencies/integration: RC-core map using extended NEC address bytes.
- Risks/study notes: comments explicitly explain why this is separate from `rc-kworld-315u.c`: same layout, different full scancode format.
