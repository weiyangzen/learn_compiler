# Research: sources/bpf-next/drivers/pmdomain/renesas/r8a7795-sysc.c

Source group: `group-003097-cdf1a955fcba`
Grouped report: `Docs/researches/groups/group-003097-cdf1a955fcba_research.md`

## `sources/bpf-next/drivers/pmdomain/renesas/r8a7795-sysc.c`
Purpose: R-Car H3/R8A7795 SYSC table plus revision-specific quirk handling. Important symbols: mutable `r8a7795_areas[]`, `NO_EXTMASK`, revision match table `r8a7795_quirks_match[]`, `r8a7795_sysc_init()`, and mutable `r8a7795_sysc_info`. Dependencies/integration: `soc_device_match()` drives runtime change of `extmask_val`; `rcar-sysc` consumes the `.init` hook. Risks/study notes: unlike most descriptors this exported info is non-const and mutated for ES2.x chips lacking `SYSCEXTMASK`, so readers should track silicon revision behavior.
