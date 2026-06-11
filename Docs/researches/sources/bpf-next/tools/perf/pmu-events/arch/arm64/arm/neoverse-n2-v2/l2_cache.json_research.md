# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/l2_cache.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/l2_cache.json`
Purpose: N2-v2 L2 cache file. It is similar to N1 but `L2D_CACHE_ALLOCATE` is now defined, and `L2D_CACHE_LMISS_RD` adds latency-sensitive read-miss tracking. Integration underpins richer L2 miss/latency analysis; study note is that the file still models L2 as unified even when read/write semantics are split.
