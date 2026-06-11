# Research: sources/bpf-next/include/linux/perf/arm_pmuv3.h

Source group: `group-003797-5b43a7935ae7`
Grouped report: `Docs/researches/groups/group-003797-5b43a7935ae7_research.md`

## `sources/bpf-next/include/linux/perf/arm_pmuv3.h`
- Constant and helper header for Arm PMUv3/related PMU event spaces and register programming.
- Important symbols are the architectural and implementation-defined event IDs, PMCR/PMOVSR/EVTYPE/USERENR bitfields, exclusion filter bits, and `PMEVN_SWITCH` for indexed register selection.
- Dependencies are generic bit macros and the architecture-specific `<asm/arm_pmuv3.h>`.
- Integration role: low-level Arm PMU implementations use these definitions to encode perf events, program PMU registers, and interpret overflow/status bits.
- Risks and study notes: event IDs mix architectural PMUv3, SPE, AMU, trace, MTE, and implementation-defined ranges, so misclassification is easy. `PMEVN_SWITCH` only covers indices 0-30 and warns otherwise, which matches general event counters but not every special counter.
