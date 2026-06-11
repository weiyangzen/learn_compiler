# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/l2_cache.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/l2_cache.json`
Purpose: N3 L2 cache file with demand/prefetch and instruction/data refinement. It adds `L2I_CACHE`, `L2I_CACHE_REFILL`, `L2I_CACHE_LMISS`, `L2D_CACHE_RW`, `L2I_CACHE_RD`, `L2D_CACHE_PRF`, and `L2D_CACHE_REFILL_PRF` beyond the usual unified-cache events. Integration makes N3’s L2 analysis materially richer; study note is that the file mixes unified-cache framing with explicit data-vs-instruction substreams.
