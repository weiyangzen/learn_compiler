# Research: sources/bpf-next/drivers/pmdomain/renesas/r8a7779-sysc.c

Source group: `group-003097-cdf1a955fcba`
Grouped report: `Docs/researches/groups/group-003097-cdf1a955fcba_research.md`

## `sources/bpf-next/drivers/pmdomain/renesas/r8a7779-sysc.c`
Purpose: R-Car H1/R8A7779 SYSC table. Important symbols: `r8a7779_areas[]`, `r8a7779_sysc_info`; CPU domains use `PD_CPU_CR` rather than `PD_CPU_NOCR`, and non-CPU domains include `sgx`, `vdp`, `imp`. Dependencies/integration: special because `rcar-sysc.c` has `CONFIG_ARCH_R8A7779` CPU power-up/down helpers that search these domains. Risks/study notes: this is the only visible table where CPU CR registers are actively controlled by SYSC.
