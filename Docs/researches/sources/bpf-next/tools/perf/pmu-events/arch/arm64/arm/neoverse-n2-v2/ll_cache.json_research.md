# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/ll_cache.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/ll_cache.json`
Purpose: N2-v2 LL-cache read-return counters. As on N1, `LL_CACHE_RD`/`LL_CACHE_MISS_RD` change meaning based on `CPUECTLR.EXTLLC`, counting either external LLC or L3 behavior. Integration is central for LL hit/miss metrics; risk is environment-dependent semantics.
