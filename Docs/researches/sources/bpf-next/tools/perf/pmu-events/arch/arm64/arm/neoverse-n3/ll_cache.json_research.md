# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/ll_cache.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/ll_cache.json`
Purpose: N3 LL-cache event set broadened beyond read-only views. It adds aggregate `LL_CACHE`, `LL_CACHE_MISS`, and `LL_CACHE_REFILL` alongside read-only variants. Integration supports more complete last-level accounting; study note is that meaning still depends on external LLC mode via `CPUECTLR.EXTLLC`.
