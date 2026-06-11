# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/ll_cache.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/ll_cache.json`
Purpose: V1 LL-cache read-return counters. It matches N1’s `LL_CACHE_RD`/`LL_CACHE_MISS_RD` with `CPUECTLR.EXTLLC`-conditioned meaning. Integration is direct support for LL hit/miss metrics; risk is environment dependence.
