# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/memory.json

Source group: `group-004514-1ae6fd86c4f9`
Grouped report: `Docs/researches/groups/group-004514-1ae6fd86c4f9_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/rocketlake/memory.json`
- Purpose: Rocket Lake memory/transactional-memory catalog combining stall events, TSX/HLE/RTM execution outcomes, load-latency sampling thresholds, and DRAM/L3-miss offcore-response classifications.
- Important fields: standard PMU keys plus `Data_LA`, `MSRIndex`/`MSRValue` for load-latency and `OCR.*` filters. The load-latency family uses one `EventCode` with different MSR thresholds.
- Notable symbol groups: `CYCLE_ACTIVITY.*`, `HLE_RETIRED.*`, `MACHINE_CLEARS.MEMORY_ORDERING`, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`, `OCR.*.{DRAM,L3_MISS,LOCAL_DRAM}`, `OFFCORE_REQUESTS.L3_MISS_DEMAND_DATA_RD`, `RTM_RETIRED.*`, `TX_EXEC.*`, `TX_MEM.*`.
- Dependencies/configuration: `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` requires `Data_LA` and MSR threshold programming; `OCR.*` again depends on offcore-response MSRs; transaction-abort classes are split into architectural retire events and lower-level transactional memory causes.
- Integration role: fills Rocket Lake’s memory-latency and TSX-specific gaps left by `cache.json`, especially for sampled long-latency loads and transactional abort diagnosis.
- Risks: repeated `DRAM`/`LOCAL_DRAM` pairs with identical visible filter values may represent intentional aliases but can confuse higher-level metric grouping; load-latency thresholds are overlapping, not disjoint histograms; TSX/HLE events are only meaningful on systems/features that actually expose those modes.
- Study notes: separate three themes: latency/stall (`CYCLE_ACTIVITY`, `MEM_TRANS_RETIRED`, `OFFCORE_REQUESTS_OUTSTANDING` companion in other file), source classification (`OCR.*`), and transactional execution (`HLE_*`, `RTM_*`, `TX_*`). Overlap across `cache.json` and this file is intentional: one is hierarchy/request oriented, this one adds latency and TSX semantics.
