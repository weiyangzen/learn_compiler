# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/memory.json

Source group: `group-004531-94cfb787ba54`
Grouped report: `Docs/researches/groups/group-004531-94cfb787ba54_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/memory.json`
- Purpose: Tiger Lake memory-latency and transactional-memory table, with coarse cycle-activity stall counters, sampled load-latency thresholds, offcore L3-miss demand reads, and TSX/RTM abort taxonomy.
- Important symbols/config: Major groups are `CYCLE_ACTIVITY.STALLS_L3_MISS`, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` using `MSRIndex: 0x3F6` threshold programming, `OFFCORE_REQUESTS.L3_MISS_DEMAND_DATA_RD`, `RTM_RETIRED.*`, `TX_EXEC.*`, and `TX_MEM.*`.
- Dependencies/integration: Depends on PEBS/data-latency support for the load-latency series and complements `cache.json`/`pipeline.json` by adding sampled threshold views instead of only aggregate counts.
- Risks/study notes: The `LOAD_LATENCY_GT_*` family all shares one base event plus different MSR thresholds; consumers must program only one thresholded interpretation at a time per counter context. RTM/TSX entries mix speculative and retired semantics, so direct comparison across families is unsafe.
