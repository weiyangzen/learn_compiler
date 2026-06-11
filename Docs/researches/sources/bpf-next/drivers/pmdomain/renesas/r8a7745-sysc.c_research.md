# Research: sources/bpf-next/drivers/pmdomain/renesas/r8a7745-sysc.c

Source group: `group-003097-cdf1a955fcba`
Grouped report: `Docs/researches/groups/group-003097-cdf1a955fcba_research.md`

## `sources/bpf-next/drivers/pmdomain/renesas/r8a7745-sysc.c`
Purpose: RZ/G1E/R8A7745 SYSC area map. Important symbols: `r8a7745_areas[]`, `r8a7745_sysc_info`; models CA7 SCU/CPUs and `sgx`. Dependencies/integration: same `rcar-sysc` backend and dt-binding pattern. Risks/study notes: CPU domains are flagged `PD_CPU_NOCR`, meaning power transitions are not controlled here.
