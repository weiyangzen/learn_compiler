# Research: sources/bpf-next/drivers/net/wireless/marvell/Makefile

Source group: `group-002824-759851a63809`
Grouped report: `Docs/researches/groups/group-002824-759851a63809_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/Makefile`
- Purpose: top-level build wiring for Marvell wireless drivers.
- Important configuration: directory objects for `libertas`, `libertas_tf`, `mwifiex`; single-object `mwl8k.o`.
- Integration role: maps Kconfig selections to compiled subtrees.
- Risks: none beyond ordinary build inclusion.
