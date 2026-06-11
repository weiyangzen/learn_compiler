# Research: sources/bpf-next/drivers/pmdomain/renesas/r8a7791-sysc.c

Source group: `group-003097-cdf1a955fcba`
Grouped report: `Docs/researches/groups/group-003097-cdf1a955fcba_research.md`

## `sources/bpf-next/drivers/pmdomain/renesas/r8a7791-sysc.c`
Purpose: R-Car M2-W/N SYSC table. Important symbols: `r8a7791_areas[]`, `r8a7791_sysc_info`; defines CA15 cluster, `sh-4a`, and `sgx`. Dependencies/integration: `rcar-sysc.c` also aliases compatible `"renesas,r8a7793-sysc"` to this info. Risks/study notes: one data source serves two compatibles, so binding compatibility relies on identical topology.
