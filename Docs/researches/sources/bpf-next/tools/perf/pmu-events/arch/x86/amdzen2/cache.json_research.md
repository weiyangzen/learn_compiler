# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen2/cache.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen2/cache.json`
Zen 2 cache/frontend/L3 catalog, largely analogous to Zen 1 but with some naming refinements such as `bp_l1_tlb_miss_l2_tlb_miss`. Important symbols cover `l2_request_*`, `l2_cache_req_stat.*`, prefetch hit/miss events, IC fetch/cache fill events, ITLB misses, invalidations, OC/IC mode switching, and L3 latency/miss counters on `L3PMC`. It is the primary dependency for Zen 2 recommended cache/TLB metrics. Risks: the file mixes multiple conceptual domains (L2, IC, ITLB, L3), and base vs page-size-specific ITLB miss names can be confused. Study notes: compare this with Zen 1 to spot where nomenclature stabilized without major structural change.
