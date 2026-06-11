# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/l1d_cache.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/l1d_cache.json`
Purpose: N2-v2 L1D cache file. It extends N1-style L1D coverage with `L1D_CACHE_LMISS_RD` for added-latency read misses while retaining refill/source/writeback/invalidation detail. Integration improves latency-aware L1D analysis; risk is that only one latency-miss subtype is present here.
