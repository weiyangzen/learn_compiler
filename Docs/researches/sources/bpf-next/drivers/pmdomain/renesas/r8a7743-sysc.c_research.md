# Research: sources/bpf-next/drivers/pmdomain/renesas/r8a7743-sysc.c

Source group: `group-003097-cdf1a955fcba`
Grouped report: `Docs/researches/groups/group-003097-cdf1a955fcba_research.md`

## `sources/bpf-next/drivers/pmdomain/renesas/r8a7743-sysc.c`
Purpose: RZ/G1M/R8A7743 SYSC area table. Important symbols: `r8a7743_areas[]`, `r8a7743_sysc_info`; defines always-on, CA15 SCU/CPUs, and `sgx`. Dependencies/integration: plugs into `rcar-sysc` using the matching dt-binding IDs. Risks/study notes: minimal file; study the parent relationships and lack of quirks/extmask customizations.
