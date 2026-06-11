# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/pantherlake/memory.json

Source group: `group-004513-f1a39d0869e1`
Grouped report: `Docs/researches/groups/group-004513-f1a39d0869e1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/pantherlake/memory.json`
Purpose: PMU catalog for non-cache-generic memory behavior: load-head stalls, memory-order machine clears, PEBS load/store latency sampling, misalignment/page splits, and selected offcore DRAM/L3-miss response events.

Important symbols/configuration: main groups are `LD_HEAD.*` on `cpu_atom`, `MACHINE_CLEARS.MEMORY_ORDERING` on both units, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` and `MEM_TRANS_RETIRED.STORE_SAMPLE` on `cpu_core` with `Data_LA` plus `MSRIndex=0x3F6` thresholds, `MISALIGN_MEM_REF.*`, `OCR.DEMAND_*` with offcore response MSR filters, and `OFFCORE_REQUESTS*_L3_MISS_DEMAND_DATA_RD`.

Dependencies: depends on the same perf JSON schema, `counter.json` unit capacities, PEBS/PDIST support for `MEM_TRANS_RETIRED.*`, and offcore-response MSR programming for `OCR.*`. The L3-miss outstanding/request pairs are tightly related to similarly named offcore families visible in `cache.json`.

Integration role: complements `cache.json` by focusing on latency-sensitive and pathologically expensive memory behaviors rather than general hierarchy traffic.

Risks: the threshold ladder (`GT_4` through `GT_2048`) is only meaningful if the matching `MSRValue` is programmed; otherwise apparent event identity is misleading. OCR events again rely on opaque `MSRValue` filters, which are correctness-critical. `MACHINE_CLEARS.MEMORY_ORDERING` exists for both units but may not be directly comparable. `LD_HEAD.*` is atom-only, so analyses built on it do not generalize to `cpu_core`.

Study notes: read this file as three distinct mechanisms: stall attribution at the head of the load buffer (`LD_HEAD.*`), precise latency sampling (`MEM_TRANS_RETIRED.*`), and offcore source classification (`OCR.*`, `OFFCORE_REQUESTS_OUTSTANDING.*`). The repeated thresholded events form a monotonic ladder useful for latency histograms, not separate phenomena.
