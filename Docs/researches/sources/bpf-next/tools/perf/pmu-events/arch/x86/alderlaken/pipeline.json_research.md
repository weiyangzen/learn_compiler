# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlaken/pipeline.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlaken/pipeline.json`
This is the main Alder Lake-N core-pipeline event catalog: arithmetic divider usage, branch retire/mispredict families, fixed/programmed clocks, retired instructions/uops, machine clears, serialization, and topdown slot accounting. Important symbols include `ARITH.*`, `BR_INST_RETIRED.*`, `BR_MISP_RETIRED.*`, `CPU_CLK_UNHALTED.*`, `INST_RETIRED.*`, `LD_BLOCKS.*`, `MACHINE_CLEARS.*`, `MISC_RETIRED*`, `SERIALIZATION.*`, `TOPDOWN_BAD_SPECULATION.*`, `TOPDOWN_BE_BOUND.*`, `TOPDOWN_FE_BOUND.*`, `TOPDOWN_RETIRING.ALL`, and `UOPS_{ISSUED,RETIRED}.*`; the file also marks multiple deprecated aliases. It is the primary dependency for the topdown metric expressions in `adln-metrics.json`. Risks: alias/deprecation density is high, fixed-counter vs programmable-counter variants have the same semantic names with `_P` or aliasing, and topdown events are architecture-specific building blocks that should not be mixed with different slot-width assumptions. Study notes: treat this as the canonical source for topdown raw counters and clock/instruction denominators.
