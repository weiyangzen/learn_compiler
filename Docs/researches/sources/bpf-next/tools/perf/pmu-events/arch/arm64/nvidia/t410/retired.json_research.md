# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/retired.json

Source group: `group-004451-e858edde4d52`
Grouped report: `Docs/researches/groups/group-004451-e858edde4d52_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/retired.json`
Provides retired/architectural completion events for T410, mostly via `ArchStdEvent` names rather than vendor raw codes. The important symbols are instruction retirement (`INST_RETIRED`, `OP_RETIRED`) and a dense branch-retirement taxonomy split by direct/indirect/return, taken/not-taken, and predicted/mispredicted. Dependencies are the arm64 architectural event namespace and perf’s alias resolution for standard PMU names. Integration role is to expose standardized retirement counters so generic perf tooling can work on this CPU without vendor-specific rewrites. Risk is double-counting or bad comparisons if users mix broad counters (`BR_RETIRED`, `BR_IND_RETIRED`) with narrower subsets. Study note: treat this file as the “ground truth retired-side branch taxonomy” that pairs naturally with speculative and stall files.
