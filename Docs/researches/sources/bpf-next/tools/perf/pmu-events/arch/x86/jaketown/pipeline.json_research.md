# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/jaketown/pipeline.json

Source group: `group-004503-a6fbb08cbac4`
Grouped report: `Docs/researches/groups/group-004503-a6fbb08cbac4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/jaketown/pipeline.json`
- Purpose: defines Jaketown core PMU events for front-end/back-end pipeline behavior, branch execution/retirement, stalls, uop flow, machine clears, and core clock/instruction accounting.
- Important symbols/configuration: the major families are `BR_INST_EXEC*`, `BR_INST_RETIRED*`, `BR_MISP_EXEC*`, `BR_MISP_RETIRED*`, `CPU_CLK_*`, `CYCLE_ACTIVITY.*`, `LD_BLOCKS*`, `LSD.*`, `RESOURCE_STALLS*`, `UOPS_*`, and `INST_RETIRED.*`. Special encodings include fixed counters (`INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, `CPU_CLK_UNHALTED.REF_TSC`), `AnyThread` qualifiers, PEBS-enabled events, and state-style counters using `CounterMask`, `Invert`, and `EdgeDetect`.
- Dependencies: relies on perf’s support for fixed counters, programmable counters, PEBS, and special qualifier bits. Several events describe thread-vs-core semantics explicitly, so consumer code must preserve that distinction.
- Integration role: this is the primary catalog for top-down and pipeline analysis on Jaketown. Many higher-level metrics would be built from these clocks, retired instructions/uops, branch classes, and stall sources.
- Risks: the file mixes very different counting models: raw occurrences, cycle occupancy, thresholded cycle predicates, and fixed-counter architectural events. Misreading `Invert`/`CounterMask`-based events such as `UOPS_EXECUTED.CORE_CYCLES_NONE` or `UOPS_ISSUED.STALL_CYCLES` would produce incorrect analysis. There are also near-duplicate names with different scope (`THREAD`, `THREAD_P`, `REF_XCLK`, `REF_TSC`).
- Study notes: read this by subsystem, not linearly. Start with clocks/instructions, then branch events, then stall/load-block/resource events, and finally uop issue/dispatch/retire events. The fixed-counter entries anchor many ratios.
