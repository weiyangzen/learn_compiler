# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/virtual-memory.json

Source group: `group-004523-5e433b72b87d`
Grouped report: `Docs/researches/groups/group-004523-5e433b72b87d_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/virtual-memory.json`
- Purpose: core PMU event definitions for Sierra Forest TLB and page-walk behavior.
- Important symbols/configuration: load/store/instruction-side TLB families are `DTLB_LOAD_MISSES`, `DTLB_STORE_MISSES`, and `ITLB_MISSES`, each split into `STLB_HIT`, `WALK_COMPLETED`, page-size-specific completions, and `WALK_PENDING`; `LD_HEAD.DTLB_MISS_AT_RET` adds a retirement-stall symptom event. All use generic counters `0-7` and `SampleAfterValue` hints.
- Dependencies: depends on standard core PMU fields (`EventCode`, `UMask`, optional `PublicDescription`) rather than uncore-only qualifiers.
- Integration role: provides the translation-side events used by perf for VM/TLB profiling and by higher-level analyses that separate second-level TLB hits from full page walks.
- Risks: `DTLB_STORE_MISSES.WALK_COMPLETED` description says “to a 1G page” while its `UMask` (`0xe`) matches the aggregate completed-walk pattern used elsewhere, suggesting a likely description error; sample periods are not uniform across all entries.
- Study notes: `WALK_PENDING` is occupancy-over-cycles, not count-of-walks; size-specific completion events are the cleanest way to distinguish 4K vs huge-page behavior without relying on derived subtraction.
