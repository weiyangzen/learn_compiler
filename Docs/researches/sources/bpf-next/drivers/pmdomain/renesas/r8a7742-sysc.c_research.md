# Research: sources/bpf-next/drivers/pmdomain/renesas/r8a7742-sysc.c

Source group: `group-003097-cdf1a955fcba`
Grouped report: `Docs/researches/groups/group-003097-cdf1a955fcba_research.md`

## `sources/bpf-next/drivers/pmdomain/renesas/r8a7742-sysc.c`
Purpose: SoC-specific RZ/G1H/R8A7742 power-area description for the generic R-Car SYSC core. Important symbols: `r8a7742_areas[]` and exported `r8a7742_sysc_info`; hierarchy covers always-on, CA15/CA7 clusters and CPUs, plus `rgx`. Dependencies/integration: consumed via `rcar-sysc.c` DT match and uses IDs from `<dt-bindings/power/r8a7742-sysc.h>`. Risks/study notes: correctness is entirely in area offsets/bits/parent IDs and flags like `PD_SCU`/`PD_CPU_NOCR`.
