# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/ll_cache.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/ll_cache.json`
Purpose: N1 last-level cache read-return view. `LL_CACHE_RD` and `LL_CACHE_MISS_RD` are explicitly tied to `CPUECTLR.EXTLLC` and distinguish external-cluster reads that hit or miss in system-level cache. Integration is critical for LL-cache hit/miss metrics; study note is that meaning changes with the external-LLC control bit.
