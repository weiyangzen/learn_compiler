# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a78/cache.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a78/cache.json`
Purpose: A78 cache/TLB catalog with added latency-miss granularity. Beyond the A77-style hierarchy, it introduces `L1D_CACHE_LMISS_RD`, `L1I_CACHE_LMISS`, `L2D_CACHE_LMISS_RD`, and `L3D_CACHE_LMISS_RD` to isolate misses with added latency. Integration is richer cache-effectiveness analysis; study risk is that “LMISS” is only name-signaled here, so consumers must verify exact semantics externally.
