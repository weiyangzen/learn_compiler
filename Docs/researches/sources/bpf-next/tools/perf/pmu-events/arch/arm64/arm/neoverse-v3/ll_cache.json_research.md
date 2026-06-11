# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/ll_cache.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/ll_cache.json`
This catalog covers last-level read traffic as seen from Neoverse V3. The important symbols are `LL_CACHE_RD` and `LL_CACHE_MISS_RD`, with semantics conditioned on `CPUECTLR.EXTLLC` choosing external LLC versus L3 interpretation. It integrates as a coarse outer-cache effectiveness signal for metrics, and the main risk is platform dependence: the same event names refer to different physical cache layers depending on system configuration.
