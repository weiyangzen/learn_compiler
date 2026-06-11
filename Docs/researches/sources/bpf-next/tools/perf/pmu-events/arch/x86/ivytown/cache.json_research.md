# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/cache.json

Source group: `group-004498-5d7a2848e70c`
Grouped report: `Docs/researches/groups/group-004498-5d7a2848e70c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivytown/cache.json`
- Purpose: Ivytown core-cache and offcore-access event catalog, spanning L1/L2/LLC behavior, memory-load source attribution, lock/store traffic, and offcore request/outstanding counts.
- Important symbols/configuration: key families are `L1D_*`, `L2_*`, `LONGEST_LAT_CACHE.*`, `MEM_LOAD_UOPS_*`, `MEM_UOPS_RETIRED.*`, `OFFCORE_REQUESTS*`, and `OFFCORE_RESPONSE.*`; many `OFFCORE_RESPONSE` entries require dual `EventCode` values plus explicit `MSRIndex`/`MSRValue` filters.
- Dependencies: the metrics file heavily depends on these events for cache-miss MPKI, data-source attribution, memory latency/bandwidth, false sharing, NUMA, and store-bound analysis.
- Integration role: this is the main bridge between core execution and uncore/memory behavior; it supplies both simple cache counters and the filtered offcore-response encodings needed for source-level latency attribution.
- Risks: `OFFCORE_RESPONSE` events are easy to misuse because their meaning lives in the `MSRValue` filter as much as the event name; one wrong filter changes the sampled traffic class completely.
- Risks: many load-source events are PEBS-only or precise-oriented, so they are not fungible with generic counts when building formulas or sampling profiles.
- Study notes: separate the file into three tiers when reading it: private-cache events, precise retired memory-source events, and filtered offcore-response encodings.
