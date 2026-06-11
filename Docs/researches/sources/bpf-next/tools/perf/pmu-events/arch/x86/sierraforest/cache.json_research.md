# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/cache.json

Source group: `group-004521-4732a0885e65`
Grouped report: `Docs/researches/groups/group-004521-4732a0885e65_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/cache.json`
- Purpose: Sierra Forest core-cache and memory-hierarchy event catalog, mixing classic cache fill/evict events, load-retirement locality, topdown-style memory stalls, and offcore response (`OCR`) filters.
- Important symbols/configuration: mostly core events on eight generic counters, with `SampleAfterValue` throughout. Some events use `Data_LA: "1"` for load/store address collection, and `OCR.*` entries add `MSRIndex`/`MSRValue` filter programming, making them binary-tooling-relevant beyond plain event code/umask pairs.
- Visible event families: L1/L2 line movement (`DL1.DIRTY_EVICTION`, `L2_LINES_IN/OUT`, `L2_REQUEST.*`), LLC references/misses (`LONGEST_LAT_CACHE.*`), frontend/load memory-bound stall breakdown, retired load locality (`MEM_LOAD_UOPS_*`), memory scheduler blocking, retired memory uops with latency thresholds, STLB/split/lock events, and filtered offcore demand/RFO responses.
- Dependencies/integration role: consumed by perf core PMU handling plus MSR-programming support for offcore response events. This is a primary Sierra Forest source for cache/memory analysis and topdown submetrics.
- Risks: offcore events require correct `MSRIndex`/`MSRValue` handling; PEBS-only latency-threshold events are constrained to counters `0,1`; and several metrics assume an LLC exists, while descriptions explicitly note “otherwise zero/L2.” Scripts must not generalize these events across different core/uncore topologies without reading the descriptions.
- Study notes: split the file into three layers: local cache structure (`L2_*`), retired-load attribution (`MEM_LOAD_UOPS_*`, `MEM_UOPS_*`), and offcore response filtering (`OCR.*`). The `TOPDOWN_FE_BOUND.ICACHE` entry shows that topdown subevents are distributed across thematic files, not isolated to `pipeline.json`.
