# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/virtual-memory.json

Source group: `group-004515-fda8596730cb`
Grouped report: `Docs/researches/groups/group-004515-fda8596730cb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/virtual-memory.json`
Purpose: Rocket Lake PMU definitions for TLB miss, STLB hit, page-walk, page-size, and flush behavior across data loads, data stores, and instruction fetch.

Important symbols/configuration:
- Load-side families: `DTLB_LOAD_MISSES.STLB_HIT`, `WALK_ACTIVE`, `WALK_COMPLETED*`, `WALK_PENDING`.
- Store-side families mirror loads via `DTLB_STORE_MISSES.*`.
- Instruction-side families: `ITLB_MISSES.STLB_HIT`, `WALK_ACTIVE`, `WALK_COMPLETED*`, `WALK_PENDING`.
- Flush events: `TLB_FLUSH.DTLB_THREAD`, `TLB_FLUSH.STLB_ANY`.
- Page-size decomposition is explicit for load/store walks (`1G`, `2M_4M`, `4K`); ITLB only shows `2M_4M` and `4K` in this subset.

Dependencies/integration role:
- `rkl-metrics.json` consumes these directly for TLB-bound and page-walk decomposition metrics such as `tma_dtlb_load`, `tma_dtlb_store`, `tma_load_stlb_miss_*`, `tma_store_stlb_miss_*`, `tma_itlb_misses`, `tma_code_stlb_miss_*`.
- These events are the raw source for separating cache/memory stalls from address-translation stalls in topdown analysis.

Risks:
- `WALK_ACTIVE`/`WALK_PENDING` are cycle or occupancy style signals, while `WALK_COMPLETED*` are completed-walk counts; formulas must not treat them interchangeably.
- Like other core events here, most are limited to counters `0-3`, which can restrict metric grouping.
- TLB flush events are attempt counters; they do not directly measure latency cost.

Study notes:
- The consistent triplet of `STLB_HIT`, `WALK_ACTIVE/PENDING`, and `WALK_COMPLETED_*` makes this file straightforward to map onto latency vs miss-source metrics.
- The split by access type and page size is what enables the deeper `tma_*_stlb_miss_{4k,2m,1g}` breakdowns.
