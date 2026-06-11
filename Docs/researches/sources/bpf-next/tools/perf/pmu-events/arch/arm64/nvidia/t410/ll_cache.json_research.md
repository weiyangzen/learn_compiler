# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/ll_cache.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/ll_cache.json`
Defines T410’s last-level cache surface via architected `L3D_*`/`LL_CACHE_*` aliases and raw L3 demand-plus-prefetch access/refill counters like `L3D_CACHE_RWL1PRFL2PRF`, `L3D_CACHE_REFILL_RWL1PRFL2PRF`, and L1/L2-prefetch-specific subevents. It backs generic LL cache metrics and dedicated L3 prefetcher-effectiveness metrics. Risks: multiple architected names intentionally map to the same hardware behavior, and the file spans both true L3 demand traffic and prefetch-originated accesses.
