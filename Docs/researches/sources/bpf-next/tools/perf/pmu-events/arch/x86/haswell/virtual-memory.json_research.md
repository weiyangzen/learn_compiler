# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/virtual-memory.json

Source group: `group-004489-9d1fc6c87bd1`
Grouped report: `Docs/researches/groups/group-004489-9d1fc6c87bd1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/virtual-memory.json`
Defines TLB, page-walk, EPT-walk, and TLB-flush events for Haswell. It covers DTLB load/store behavior, ITLB misses, PMH walk duration, and walker load sources at different cache levels.

Important event families are `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, `ITLB.ITLB_FLUSH`, `EPT.WALK_CYCLES`, `PAGE_WALKER_LOADS.*`, and `TLB_FLUSH.*`. The file consistently separates “miss causes walk”, “STLB hit”, “walk completed” by page size, and “walk duration”, which makes it directly useful for composing latency and footprint metrics.

Integration role is explicit in [hsw-metrics.json](/home/sansha/Github/learn_compiler/sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/hsw-metrics.json): metrics such as `tma_dtlb_load`, `tma_dtlb_store`, `tma_itlb_misses`, and `tma_info_memory_tlb_page_walks_utilization` reference these events.

Risks come from page-size interpretation and virtualization context. Some counters are generic across 4K/2M/1G walks, some are page-size-specific, and the EPT-specific events only matter under nested translation. Study notes: for analysis, pair `*_WALK_DURATION` with `*_STLB_HIT` and `*_WALK_COMPLETED_*` to separate reach from cost.
