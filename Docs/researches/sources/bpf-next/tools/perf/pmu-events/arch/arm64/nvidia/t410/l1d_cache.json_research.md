# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/l1d_cache.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/l1d_cache.json`
A very detailed T410 L1D cache taxonomy covering architected accesses/refills/writebacks/invalidation, demand vs prefetch families, inner vs outer refill sources, “first hit after prefetch” counters, LFB-hit variants, and raw outer-source subevents for LLC/DRAM/remote memory. It is the base for many sibling metrics on miss ratio and prefetch effectiveness. Risks are complexity and semantics: first-hit counters are one-time usefulness markers, not general hit counts, and several events intentionally count overlapping traffic classes.
