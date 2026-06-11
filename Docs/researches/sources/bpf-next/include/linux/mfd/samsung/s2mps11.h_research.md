# Research: sources/bpf-next/include/linux/mfd/samsung/s2mps11.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/samsung/s2mps11.h`
S2MPS11-specific register map, regulator IDs, selector masks, voltage-table sizes, PWRHOLD bit, and ramp-control shifts. Important symbols include distinct voltage-count macros for specific buck groups (`BUCK12346`, `BUCK5`, `BUCK7810`, `BUCK9`) showing that not all bucks share the same selector space. Main risk is grouping assumptions: regulator code must dispatch per-buck characteristics correctly.
