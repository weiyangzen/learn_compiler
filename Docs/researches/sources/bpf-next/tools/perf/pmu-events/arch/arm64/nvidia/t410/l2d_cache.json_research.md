# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/l2d_cache.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/l2d_cache.json`
Defines T410 unified L2 behavior with architected aliases and a rich raw subevent set for instruction-fetch refills, page-table-walk refills, prefetch refills, LFB hits caused by L2 HW prefetch, L1-prefetch access/refill, back-snoop virtual-aliasing, and prefetch-usefulness markers. It is central to demand/prefetch traffic decomposition between L1 and L3. Risks are high subtlety: the unified cache includes instruction-side effects, and some counters explicitly describe pending-refill/LFB-hit semantics rather than normal cache hits.
