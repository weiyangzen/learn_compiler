# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/virtual-memory.json

Source group: `group-004497-e324b01994a1`
Grouped report: `Docs/researches/groups/group-004497-e324b01994a1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/virtual-memory.json`
- Purpose: core-side TLB/page-walk catalog for Ice Lake Xeon, covering DTLB load/store misses, ITLB misses, walk activity/completion, and TLB flushes.
- Important symbols/config: event families are `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, and `TLB_FLUSH.*`. Several entries use `CounterMask: "1"` to reinterpret a base event as active-cycle counting rather than raw occurrences.
- Dependencies: the same `EventCode`/`UMask` pair can mean either occupancy-like or occurrence-like behavior depending on `CounterMask`, e.g. `WALK_ACTIVE` versus `WALK_PENDING`. `SampleAfterValue` is consistently present, suggesting these are intended to be sample-friendly defaults.
- Integration role: feeds perf’s virtual-memory/TLB analysis for core execution and is a direct dependency surface for higher-level metrics that estimate TLB cost.
- Risks: visible definitions include `WALK_ACTIVE`, `WALK_COMPLETED`, and `WALK_PENDING`, but not `WALK_DURATION`; if another metric file references `WALK_DURATION`, that dependency is not satisfied within this prompt subset. Analysts also need to distinguish STLB-hit events from true hardware page walks.
- Study notes: group by access type first: load, store, instruction. The most decision-useful split is usually STLB hit versus full walk, then by page size for completed walks.
