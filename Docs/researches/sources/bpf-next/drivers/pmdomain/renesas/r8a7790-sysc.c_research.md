# Research: sources/bpf-next/drivers/pmdomain/renesas/r8a7790-sysc.c

Source group: `group-003097-cdf1a955fcba`
Grouped report: `Docs/researches/groups/group-003097-cdf1a955fcba_research.md`

## `sources/bpf-next/drivers/pmdomain/renesas/r8a7790-sysc.c`
Purpose: R-Car H2/R8A7790 SYSC topology. Important symbols: `r8a7790_areas[]`, `r8a7790_sysc_info`; dual clusters (CA15 + CA7), `sh-4a`, `rgx`, and `imp`. Dependencies/integration: consumed by `rcar-sysc` and dt-binding IDs. Risks/study notes: more complex than single-cluster parts; both CPU cluster hierarchies must be correct.
