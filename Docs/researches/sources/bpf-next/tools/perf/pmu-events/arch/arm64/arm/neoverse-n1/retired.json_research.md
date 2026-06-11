# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/retired.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/retired.json`
Purpose: N1 architecturally retired event definitions. It covers `SW_INCR`, `INST_RETIRED`, context/TTBR writes, `BR_RETIRED`, and `BR_MIS_PRED_RETIRED`, with good operational notes. Integration is the retired-side anchor for IPC and branch metrics; study note is that `SW_INCR` is explicitly software-instrumentation oriented, not hardware-observed work.
