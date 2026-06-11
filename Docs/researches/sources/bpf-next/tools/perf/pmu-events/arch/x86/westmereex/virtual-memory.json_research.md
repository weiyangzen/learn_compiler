# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereex/virtual-memory.json

Source group: `group-004534-c4f6c9caadac`
Grouped report: `Docs/researches/groups/group-004534-c4f6c9caadac_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereex/virtual-memory.json`
- Purpose: TLB and page-walk event catalog for Westmere-EX, plus a few PEBS retirement events for TLB-missing loads/stores.
- Important symbols/config: `DTLB_LOAD_MISSES.*`, `DTLB_MISSES.*`, `ITLB_MISSES.*`, `ITLB_FLUSH`, `LARGE_ITLB.HIT`, `EPT.WALK_CYCLES`, `ITLB_MISS_RETIRED`, `MEM_LOAD_RETIRED.DTLB_MISS`, and `MEM_STORE_RETIRED.DTLB_MISS`. The file distinguishes walk completion, walk cycles, STLB hits, and large-page behavior.
- Dependencies/integration role: complements cache/memory data with translation-side latency and virtualization overhead (`EPT.WALK_CYCLES`).
- Risks: `DTLB_LOAD_MISSES.*` and `DTLB_MISSES.*` are similar but not identical families; the `PDE_MISS` description explicitly notes 2M-page counting behavior, so naïve comparisons can be wrong. Retired PEBS events and speculative miss events measure different phases of execution.
- Study notes: use this file to separate translation bottlenecks from cache bottlenecks. Large-page and EPT-specific counters are the main architecture-specific signals.
