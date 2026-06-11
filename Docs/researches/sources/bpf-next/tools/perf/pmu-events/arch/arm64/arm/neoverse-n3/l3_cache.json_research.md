# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/l3_cache.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/l3_cache.json`
Purpose: N3 L3 cache file. It includes prior L3 access/refill/read/latency-miss events and adds `L3D_CACHE_MISS` for explicit miss counts. Integration improves last-level cache accounting; risk is potential overlap between `L3D_CACHE_REFILL`, `L3D_CACHE_LMISS_RD`, and `L3D_CACHE_MISS` if a consumer assumes they are interchangeable.
