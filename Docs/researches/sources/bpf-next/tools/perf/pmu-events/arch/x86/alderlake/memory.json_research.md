# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/memory.json

Source group: `group-004458-c0c3f9c18b97`
Grouped report: `Docs/researches/groups/group-004458-c0c3f9c18b97_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/memory.json`
- Purpose: memory-latency and demand-load stall catalog, with both atom-side retirement-head stall events and core-side demand-load/memory-activity plus OCR DRAM/L3-miss filters.
- Important symbols/configuration: atom-side `LD_HEAD.*` explains retirement blockage categories; core-side `MEMORY_ACTIVITY.*`, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`, `MEM_TRANS_RETIRED.STORE_SAMPLE`, `OCR.*.(DRAM|L3_MISS)`, and `OFFCORE_REQUESTS*.L3_MISS_DEMAND_DATA_RD` target deeper latency attribution.
- Dependencies: precise latency sampling depends on `Data_LA` and `MSRIndex/MSRValue` threshold programming. OCR events again rely on offcore response filter MSRs, with different encodings for `cpu_atom` vs `cpu_core`.
- Integration role: this file narrows from generic cache events into latency-sensitive memory diagnosis: where a load stalled, whether it reached DRAM, and whether it missed L3.
- Risks: there is semantic overlap with `cache.json` and `pipeline.json` (`CYCLE_ACTIVITY.*` appears elsewhere), so consumers must know which file supplied the chosen definition. `L3_MISS_LOCAL` is explicitly an alias, not a distinct locality-qualified event. Threshold events count sampled loads above a bound, not exact latency histograms.
- Study notes: the file splits cleanly into atom retirement-head stalls, machine-clear ordering, core demand-load stall counters, sampled load-latency thresholds, and OCR/offcore DRAM-vs-L3-miss filters. The threshold ladder `4..1024` cycles is useful for building coarse cumulative latency curves.
