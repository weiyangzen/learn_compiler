# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/l1d_cache.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n1/l1d_cache.json`
Purpose: documented N1 L1D cache event set. It covers accesses, refills, read/write splits, inner/outer sources, victim/clean writebacks, and invalidations, with detailed notes on atomic operations and exclusions. Integration is a good base for L1D effectiveness metrics; study risks are the nuanced exclusion rules and that counts can reflect cache-line or access granularity depending on event.
