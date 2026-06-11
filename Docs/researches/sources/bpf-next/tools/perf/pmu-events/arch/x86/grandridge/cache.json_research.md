# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/cache.json

Source group: `group-004484-f4270c51b459`
Grouped report: `Docs/researches/groups/group-004484-f4270c51b459_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/cache.json`
Grand Ridge cache file is much broader: L1/L2 fills/evictions, `L2_REQUEST.*`, `LONGEST_LAT_CACHE.*`, stall attribution (`MEM_BOUND_STALLS_*`), memory retire hit/miss families, scheduler blocks, PEBS-tagged load-latency thresholds via `MSRIndex 0x3F6`, and `OCR.*` offcore-response events. It is tightly coupled to `grr-metrics.json`; main risks are architecture-specific semantics under reused names, mixed counter eligibility (`LOAD_LATENCY_GT_*` only on counters `0,1`), and heavy dependence on auxiliary MSR programming.
