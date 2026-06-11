# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/l2_cache.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/l2_cache.json`
Purpose: N1 L2 unified-cache event set. It includes access, refill, writeback, allocate, read/write split, victim/clean writeback, and invalidation events. Integration is as the L2 backing for miss-ratio/MPKI metrics; study note is that `L2D_CACHE_ALLOCATE` is marked `TBD`, so consumers should avoid overclaiming its semantics from this file alone.
