# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/virtual-memory.json

Source group: `group-004492-c1d94bd4eda4`
Grouped report: `Docs/researches/groups/group-004492-c1d94bd4eda4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/virtual-memory.json`
- Purpose: core PMU event table for HaswellX virtual-memory translation behavior: DTLB/ITLB misses, page walks, EPT walks, page-walker cache hit levels, and TLB flushes.
- Important symbols/config: primary families are `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, `EPT.WALK_CYCLES`, `PAGE_WALKER_LOADS.*`, and `TLB_FLUSH.*`. Most records carry `SampleAfterValue`, and some have `Errata: HSD25`.
- Dependencies/integration: fits the generic core PMU-event schema rather than an uncore unit-specific schema; intended for translation and virtualization analysis in perf.
- Risks: interpretation is subtle because several events are composites (`STLB_HIT`, `WALK_COMPLETED`) while others split by page size. `PAGE_WALKER_LOADS.*L3` and `*MEMORY` explicitly note erratum `HSD25`, so measurements may need caution. Some descriptions contain small copy/paste inaccuracies (`ITLB_MISSES` text mentioning DTLB/store wording).
- Study notes: pair cause/duration events when studying translation cost: e.g. `MISS_CAUSES_A_WALK` plus `WALK_DURATION`, then drill into page size and walker load location. EPT-prefixed events separate guest-translation overhead from normal page-table walks.
