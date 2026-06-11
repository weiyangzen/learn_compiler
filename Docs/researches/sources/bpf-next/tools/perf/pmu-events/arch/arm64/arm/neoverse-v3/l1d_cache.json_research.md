# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/l1d_cache.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/l1d_cache.json`
This is the Neoverse V3 L1 data-cache event catalog, spanning accesses, misses, refills, write-backs, invalidations, prefetch, and source locality. Important symbols include `L1D_CACHE`, `L1D_CACHE_REFILL`, `L1D_CACHE_WB`, `L1D_CACHE_REFILL_INNER`, `L1D_CACHE_REFILL_OUTER`, and demand/prefetch/hardware-prefetch splits; these feed the miss-ratio and MPKI metrics. It integrates as the primary data-cache observability layer, with risk centered on overlapping semantics: some counters count accesses to refill/write buffers and atomics as both read and write, so they do not map cleanly to source-level load/store counts.
