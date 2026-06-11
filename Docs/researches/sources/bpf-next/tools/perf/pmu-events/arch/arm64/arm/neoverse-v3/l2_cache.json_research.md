# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/l2_cache.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/l2_cache.json`
This file exposes Neoverse V3 unified L2 cache counters for accesses, refills, write-backs, invalidations, misses, and prefetch-origin traffic. Important symbols are `L2D_CACHE`, `L2D_CACHE_REFILL`, `L2D_CACHE_WB`, `L2D_CACHE_LMISS_RD`, plus custom `L2D_CACHE_L1HWPRF` and `L2D_CACHE_REFILL_L1HWPRF` with event codes `0x1B8`/`0x1B9`. It integrates as the shared L2 data/instruction cache accounting layer; the main risk is remembering that this “D” namespace is still a unified cache domain, so instruction fetch and translation-related traffic can contribute to some counters.
