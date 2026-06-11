# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/l1d_cache.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/l1d_cache.json`
Purpose: V1 L1D cache file. It matches N2-v2-style documented L1D coverage, including `L1D_CACHE_LMISS_RD`, refill/source splits, and writeback/invalidation variants. Integration supports latency-aware L1D metrics; risk is none beyond the usual cache-line vs access-count distinctions.
