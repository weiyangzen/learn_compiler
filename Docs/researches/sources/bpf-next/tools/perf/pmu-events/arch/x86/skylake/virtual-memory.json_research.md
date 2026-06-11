# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/virtual-memory.json

Source group: `group-004525-9f3e5907d646`
Grouped report: `Docs/researches/groups/group-004525-9f3e5907d646_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/virtual-memory.json`
- Purpose: Skylake TLB/page-walk event table covering DTLB load/store misses, ITLB misses, EPT walks, and flush activity.
- Important fields: standard PMU encoding (`EventCode`, `UMask`, `Counter`) plus `CounterMask` for “cycles with at least one PMH busy” variants and `SampleAfterValue` defaults for sampling.
- Key symbols/configuration: the file consistently splits demand load/store/code translation misses into `MISS_CAUSES_A_WALK`, `STLB_HIT`, `WALK_ACTIVE`, `WALK_COMPLETED`, page-size-specific `WALK_COMPLETED_*`, and `WALK_PENDING`. It also adds `EPT.WALK_PENDING`, `ITLB.ITLB_FLUSH`, and `TLB_FLUSH.*`.
- Dependencies: many visible `skl-metrics.json` expressions directly consume these names, especially `DTLB_*`, `ITLB_MISSES.*`, and `EPT.WALK_PENDING`, to estimate TLB pressure, page walk utilization, and page-size mix.
- Integration role: this file is the raw translation subsystem feed for higher-level Topdown memory/TLB metrics and any perf report that wants page-walk cost rather than generic cache stall cost.
- Risks: `WALK_ACTIVE` and `WALK_PENDING` are different count domains; the former can be thresholded by `CounterMask`, while the latter is a per-PMH occupancy-style accumulation. The descriptions explicitly exclude EPT duration from several Skylake walk events, so virtualized workloads need the separate `EPT.WALK_PENDING` signal.
- Study notes: load, store, and code paths are modeled symmetrically enough to compare them directly. Page-size-specific completed-walk events are the easiest entry point for studying huge-page effectiveness.
