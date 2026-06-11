# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/l3_cache.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/l3_cache.json`
Purpose: N1 L3 cache event definitions. It provides allocate, refill, access, and `L3D_CACHE_RD`, but only the first three are clearly described and `L3D_CACHE_RD` is `TBD`. Integration is for last-level cache metrics when present; risk is incomplete local semantics for read-only L3 access.
