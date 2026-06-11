# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/memory.json

Source group: `group-004495-fc96dd4e961f`
Grouped report: `Docs/researches/groups/group-004495-fc96dd4e961f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/memory.json`
- Purpose: raw memory/offcore/transaction-related PMU event definitions for Ice Lake Xeon. This is the source catalog that derived metrics consume.
- Important symbols/configuration:
  - Core fields are `EventName`, `EventCode`, `UMask`, `Counter`, plus optional `CounterMask`, `MSRIndex`, `MSRValue`, `Data_LA`, `Deprecated`, `PublicDescription`, `SampleAfterValue`.
  - Major event families:
    - Stall and ordering events: `CYCLE_ACTIVITY.STALLS_L3_MISS`, `MACHINE_CLEARS.MEMORY_ORDERING`.
    - Latency-threshold sampling bins: `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_{4,8,16,32,64,128,256,512}` with `MSRIndex: 0x3F6` and threshold-specific `MSRValue`.
    - Offcore response filter events (`OCR.*`) for code reads, data reads, RFOs, prefetches, streaming writes, and aggregated `READS_TO_CORE`, each distinguished by `MSRValue`.
    - Outstanding miss tracking: `OFFCORE_REQUESTS.L3_MISS_DEMAND_DATA_RD` and `OFFCORE_REQUESTS_OUTSTANDING.*`.
    - TSX/RTM events: `RTM_RETIRED.*`, `TX_EXEC.*`, `TX_MEM.*`.
- Dependencies:
  - `OCR.*` events rely on offcore response MSRs (`MSRIndex: 0x1a6,0x1a7`) and encoded filter masks in `MSRValue`; these are architecture-specific ABI-like encodings.
  - Latency sampling events depend on load-latency machinery via `Data_LA` and the threshold MSR.
  - Many `icx-metrics.json` formulas reference these exact `EventName` strings.
- Integration role: this file is the raw memory-event vocabulary for `perf` on `icelakex`. Metrics use it to classify DRAM/local/remote/SNC responses, stall behavior, and TSX abort causes.
- Risks:
  - `MSRValue` filter constants are opaque and easy to misconfigure; a one-bit error changes semantic meaning completely.
  - “Local”, “remote”, and `SNC_DRAM` distinctions are topology-sensitive and easy to misinterpret.
  - `OFFCORE_REQUESTS_OUTSTANDING.L3_MISS_DEMAND_DATA_RD` is explicitly `Deprecated`, so downstream use should prefer the newer cycle-qualified forms.
  - `SampleAfterValue` differs widely, so sampling behavior/noise will differ across events.
  - Load-latency events count “randomly selected loads”; they are not simple deterministic totals.
- Study notes:
  - Treat `OCR.*` entries as filtered views over the same offcore machinery; compare names against `MSRValue` patterns instead of memorizing each one separately.
  - The thresholded `MEM_TRANS_RETIRED` series forms a latency histogram approximation.
  - TSX coverage spans both retired transaction outcomes and speculative abort reasons; derived metrics can combine both styles.
