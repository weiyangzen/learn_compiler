# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/cache.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/cache.json`
Expanded AmpereOneX cache/TLB catalog: standard cache/TLB events plus demand/prefetch breakdowns (`L1D_CACHE_RW`, `L1D_CACHE_PRFM`, `L1D_CACHE_REFILL_PRFM`), TLB read/write splits, custom `L1D_TLB_MISS`, and prefetch training counters. It directly underpins extra cache metrics in `metrics.json`; visible risks are the errata tag on `L1D_CACHE_INVAL` and configuration/semantic complexity around prefetch-vs-demand counters.
