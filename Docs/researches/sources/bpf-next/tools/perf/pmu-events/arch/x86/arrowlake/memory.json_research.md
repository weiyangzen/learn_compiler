# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/memory.json

Source group: `group-004463-d427dd83c955`
Grouped report: `Docs/researches/groups/group-004463-d427dd83c955_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/memory.json`
Defines Arrow Lake memory-ordering and load-latency events outside the broader cache catalog, with emphasis on load-buffer head stalls, machine clears, latency-threshold sampling, misalignment/page-split tracking, and selected offcore/L3-miss filters.

The dominant family is `LD_HEAD.*`, which decomposes oldest-load stalls into L1 miss, WCB full, store address/data blocking, page walks, and “other”; many variants add `_AT_RET`, indicating overlap with retirement blockage. Core-specific latency sampling uses `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` and `STORE_SAMPLE`, configured via `MSRIndex 0x3F6` plus threshold `MSRValue`s and `Data_LA=1`. The file also includes offcore/OCR memory filters (`OCR.DEMAND_DATA_RD.DRAM`, `OCR.*L3_MISS`, `OFFCORE_REQUESTS*L3_MISS*`) that depend on response MSRs.

Integration role: this is perf’s data source for memory-latency sampling and fine-grained load-head stall diagnosis, complementing the broader cache/offcore events in `cache.json`. It appears tuned for both topdown memory-bound analysis and PEBS-style latency profiling.

Risks: the same conceptual event exists in different unit namespaces with different precision and wording; threshold events are only valid on specific counters and require the MSR threshold to be programmed exactly; several atom/lowpower `LD_HEAD` masks are easy to misuse because names differ only by `_AT_RET`. Study notes: first distinguish occupancy/stall-cycle events (`LD_HEAD.*`) from sampled retired-latency events (`MEM_TRANS_RETIRED.*`), then treat OCR/offcore filters as a separate response-class mechanism.
