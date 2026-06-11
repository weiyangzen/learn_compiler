# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/cache.json

Source group: `group-004516-945d6b1e72ab`
Grouped report: `Docs/researches/groups/group-004516-945d6b1e72ab_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sandybridge/cache.json`
- Purpose: Sandy Bridge core cache/offcore PMU event table for `perf`, spanning L1D/L2 activity, LLC references/misses, PEBS memory-load/source events, and a very large `OFFCORE_RESPONSE.*` matrix.
- Important fields: `EventName`, `EventCode`, `UMask`, `Counter`, `CounterMask`, `AnyThread`, `PEBS`, and for offcore filters `MSRIndex`/`MSRValue`; several events are counter-constrained (`Counter: "2"` for `L1D_PEND_MISS.*`, fixed programmable subsets elsewhere).
- Dependencies/integration: depends on Sandy Bridge PMU semantics and offcore response MSRs `0x1a6/0x1a7`; this data is consumed by perf’s pmu-events loader so higher-level metrics can reference symbolic names instead of raw encodings.
- Risks/study notes: this file is encoding-heavy and typo-prone; small mistakes in `MSRValue`, `UMask`, or counter affinity silently misprogram events. Study it in clusters: L1/L2 events, `MEM_LOAD_UOPS*` PEBS source attribution, then `OFFCORE_REQUESTS*` and `OFFCORE_RESPONSE*` filters.
