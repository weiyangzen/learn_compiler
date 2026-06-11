# Research: sources/bpf-next/drivers/pmdomain/renesas/r8a774c0-sysc.c

Source group: `group-003097-cdf1a955fcba`
Grouped report: `Docs/researches/groups/group-003097-cdf1a955fcba_research.md`

## `sources/bpf-next/drivers/pmdomain/renesas/r8a774c0-sysc.c`
Purpose: RZ/G2E/R8A774C0 SYSC table with silicon-revision fixup. Important symbols: mutable `r8a774c0_areas[]`, revision match table `r8a774c0[]`, `r8a774c0_sysc_init()` swapping 3DG entries for ES1.0, and `r8a774c0_sysc_info` with extmask fields. Dependencies/integration: depends on `soc_device_match()` and the `rcar-sysc` optional `.init` hook. Risks/study notes: one of the few tables where runtime mutation happens; if the revision check changes, hierarchy for 3DG domains changes too.
