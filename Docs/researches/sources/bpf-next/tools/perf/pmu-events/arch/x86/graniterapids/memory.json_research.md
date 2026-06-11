# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/memory.json

Source group: `group-004486-b9e9f57a598c`
Grouped report: `Docs/researches/groups/group-004486-b9e9f57a598c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/memory.json`
- Purpose: raw Granite Rapids memory/transaction/offcore PMU event catalog for `perf`, with events for stall attribution, offcore response classes, latency-threshold sampling, RTM/TSX behavior, and memory-ordering clears.
- Important symbols/configuration: core stall events include `CYCLE_ACTIVITY.*` and `MEMORY_ACTIVITY.*`; latency-sampled loads use `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` with `Data_LA=1` and `MSRIndex 0x3F6`; offcore response events use paired `EventCode: "0x2A,0x2B"` plus `MSRIndex: "0x1a6,0x1a7"`/`MSRValue` filters (`OCR.*`); transaction events include `RTM_RETIRED.*` and `TX_MEM.*`.
- Dependencies/integration: `gnr-metrics.json` consumes many of these directly for memory-bound, NUMA, offcore bandwidth, page-walk, and synchronization metrics, especially `MEMORY_ACTIVITY.STALLS_*`, `OFFCORE_REQUESTS*`, `OCR.READS_TO_CORE.*`, `OCR.DEMAND_*`, and `MACHINE_CLEARS.MEMORY_ORDERING`.
- Integration role: complements `frontend.json` by providing the memory-side primitives needed for TMA backend/memory decomposition and for standalone NUMA/IO/latency metrics. The `OCR.*` entries are especially important because they encode response-source classification in MSR filters rather than separate event names.
- Risks/study notes: `OCR.*` definitions are fragile because semantics live in large `MSRValue` bitmasks; any schema/parser bug here corrupts locality analysis. Latency-threshold events are sampled, not exact counts, so they are best read as profiling triggers. Study the three layers separately: stall events, offcore response filters, then RTM/TSX events.
