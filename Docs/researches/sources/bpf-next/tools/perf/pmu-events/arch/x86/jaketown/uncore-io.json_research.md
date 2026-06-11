# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/jaketown/uncore-io.json

Source group: `group-004504-95cf1ac0c5a5`
Grouped report: `Docs/researches/groups/group-004504-95cf1ac0c5a5_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/jaketown/uncore-io.json`
- Purpose: event catalog for the Jaketown `R2PCIe` uncore IO/ring agent, covering ring utilization, ingress/egress queue pressure, and credits used to move traffic into the IIO.
- Important symbols/configuration: all events use `Unit: "R2PCIe"` and `PerPkg: "1"`. Core families are IIO credit lifecycle (`UNC_R2_IIO_CREDITS_ACQUIRED/REJECT/USED.{DRS,NCB,NCS}`), ring occupancy by ring/direction/polarity (`UNC_R2_RING_{AD,AK,BL}_USED.*`, `UNC_R2_RING_IV_USED.ANY`), ingress state (`UNC_R2_RxR_*`) and egress state (`UNC_R2_TxR_*`). Counter availability matters: many egress events are `Counter: "0"` only, while ring usage and clocks allow `0,1,2,3`.
- Dependencies: depends on perf’s Intel uncore event parser and on the kernel PMU driver for the `R2PCIe` unit. The `UMask` values are essential because several logical events share a single `EventCode`.
- Integration role: complements the broader interconnect file by isolating the R2PCIe/IIO path. These names are what performance tooling will use to diagnose PCIe-side backpressure, ring contention, and credit starvation.
- Risks: descriptions repeatedly say credits are “either NCB or NCS” even on `.DRS` variants, so the prose is not fully trustworthy without cross-checking the event names and masks. The file is narrow and counter-constrained, so analysts must watch multiplexing and counter collisions when combining ingress, egress, and ring metrics.
- Study notes: a useful reading order is clocks -> credits -> ring-used -> ingress -> egress. The model is consistent: `ACQUIRED` counts admissions, `REJECT` shows backpressure, `USED` measures residency, and `CYCLES_NE/FULL` plus occupancy-style events quantify queue depth and saturation.
