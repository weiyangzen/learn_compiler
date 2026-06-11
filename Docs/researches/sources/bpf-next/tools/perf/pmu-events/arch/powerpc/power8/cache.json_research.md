# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power8/cache.json

Source group: `group-004452-9b061a9f9954`
Grouped report: `Docs/researches/groups/group-004452-9b061a9f9954_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power8/cache.json`
- Purpose: POWER8 data-cache and data-source event catalog, centered on L1 miss/reload provenance and TLB/tablewalk-related cache sources.
- Important symbols/config: the dominant family is `PM_DATA_FROM_*` with locality/source breakdowns (`L2`, `L3`, `LL4`, `RL2L3_*`, `DL2L3_*`, `LMEM`, `RMEM`, off-chip/on-chip cache). It also includes `PM_LD_REF_L1`, `PM_LD_MISS_L1`, `PM_ST_MISS_L1`, and reload-all counters.
- Dependencies: descriptions frequently mention `MMCR1[16]`, so event semantics change based on PMU configuration. Names here match many source identifiers used by derived locality metrics elsewhere in the tree.
- Integration role: provides the raw source-of-data taxonomy needed for cache-miss and locality analysis on POWER8.
- Risks: there is visible overlap with `power8/memory.json` for several `PM_DATA_FROM_*` names, so any merge/generation step must handle duplicates consistently. Many `PublicDescription` fields are empty or redundant.
- Study notes: group events into “local cache”, “same-chip peer cache”, “remote/distant peer cache”, and “memory/L4” buckets; that is the mental model the file encodes.
