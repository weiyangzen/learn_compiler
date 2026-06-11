# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/memory.json

Source group: `group-004517-2f77bd2e931c`
Grouped report: `Docs/researches/groups/group-004517-2f77bd2e931c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/memory.json`
- Purpose: memory-latency/bandwidth/transactional-memory event catalog focused on demand-load stalls, latency-threshold sampling, DRAM source classification, and TSX/RTM memory aborts.
- Important symbols/config: `MEMORY_ACTIVITY.*`, `CYCLE_ACTIVITY.STALLS_L3_MISS`, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`, `MEM_TRANS_RETIRED.STORE_SAMPLE`, many `OCR.*` DRAM/local/remote/SNC filters, `OFFCORE_REQUESTS.*`, `RTM_RETIRED.*`, and `TX_MEM.*`.
- Dependencies/integration: latency-threshold events use `Data_LA` plus `MSRIndex 0x3F6` with threshold `MSRValue`s, so they are sampling-oriented rather than plain counts; offcore memory-source events again depend on `0x2A,0x2B` and filter MSRs.
- Risks: several names overlap conceptually with `cache.json` offcore families, so file boundaries are topical rather than strict; threshold events count “randomly selected loads,” not all loads; SNC/local/remote distinctions are topology-dependent and can be misinterpreted on differently configured systems.
- Study notes: organize this file into stall cycles, sampled latency thresholds, memory-source attribution, and TSX/RTM diagnostics; the threshold ladder (`>4` to `>1024`) is the main progression to understand.
