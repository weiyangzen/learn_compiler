# Research: sources/bpf-next/drivers/pmdomain/renesas/r8a779g0-sysc.c

Source group: `group-003097-cdf1a955fcba`
Grouped report: `Docs/researches/groups/group-003097-cdf1a955fcba_research.md`

## `sources/bpf-next/drivers/pmdomain/renesas/r8a779g0-sysc.c`
Purpose: R-Car V4H/R8A779G0 Gen4 SYSC topology. Important symbols: `r8a779g0_areas[]`, `r8a779g0_sysc_info`; one CPU subtree plus many accelerator/media domains under `a3ir`, and graphics hierarchy `a33dga` -> `a23dgb`. Dependencies/integration: standard Gen4 backend table. Risks/study notes: good example of non-CPU Gen4 domain fan-out.
