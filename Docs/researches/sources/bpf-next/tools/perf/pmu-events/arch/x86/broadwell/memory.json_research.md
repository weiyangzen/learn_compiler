# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/memory.json

Source group: `group-004466-cb64872b90ae`
Grouped report: `Docs/researches/groups/group-004466-cb64872b90ae_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/memory.json`
- Purpose: Broadwell core-PMU event catalog for memory behavior, TSX/HLE/RTM activity, misalignment, machine clears from memory ordering, sampled load-latency thresholds, and a very large `OFFCORE_RESPONSE.*` matrix.
- Important symbols/configuration: events are expressed as JSON records with `EventName`, `EventCode`, `UMask`, `Counter`, optional `PEBS`, `Data_LA`, `MSRIndex`, `MSRValue`, `Errata`, and `SampleAfterValue`. Notable families are `HLE_RETIRED.*`, `RTM_RETIRED.*`, `TX_EXEC.*`, `TX_MEM.*`, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`, `MISALIGN_MEM_REF.*`, `MACHINE_CLEARS.MEMORY_ORDERING`, and many `OFFCORE_RESPONSE.*`.
- Dependencies: tightly bound to Broadwell PMU semantics, especially PEBS support, counter constraints, and model-specific MSRs. `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` depends on `MSRIndex 0x3F6` and uses counter `3` plus `Data_LA=1`; `OFFCORE_RESPONSE.*` depends on `MSRIndex 0x1a6,0x1a7` and encoded `MSRValue` filters.
- Integration role: this is data that `perf` can ingest to expose stable symbolic event names instead of raw event encodings; the `OFFCORE_RESPONSE` block gives precomposed request/supplier/snoop combinations that higher-level tools can select directly.
- Risks: the file is highly repetitive and string-encoded, so transcription errors in `MSRValue`, `UMask`, or counter restrictions are hard to detect mechanically. Errata-tagged latency events (`BDM100`, `BDM35`) and transaction/page-precise events require caution when interpreting results.
- Study notes: the `OFFCORE_RESPONSE` naming scheme is the main structure to learn: request class (`DEMAND_DATA_RD`, `PF_L2_DATA_RD`, `ALL_RFO`, etc.) + cache outcome (`L3_HIT`, `L3_MISS_LOCAL_DRAM`, `SUPPLIER_NONE`) + snoop result. TSX-related families split cleanly into retired outcomes (`HLE_RETIRED.*`, `RTM_RETIRED.*`) versus causal categories (`TX_EXEC.*`, `TX_MEM.*`).
