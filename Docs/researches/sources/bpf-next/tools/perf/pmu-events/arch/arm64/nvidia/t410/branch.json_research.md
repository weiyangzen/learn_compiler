# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/branch.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/branch.json`
Defines NVIDIA T410 branch-prediction events: standard `BR_MIS_PRED`/`BR_PRED` plus raw counters for BTB context updates, direction-mispredict subtypes, polymorphic indirect predictor usage/mispredicts, and indirect predictor region reclamation. It extends generic branch analysis with implementation-specific predictor internals. Risk is portability: the raw predictor-detail events are highly microarchitecture-specific and not comparable across vendors.
