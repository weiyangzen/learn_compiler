# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlaken/memory.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlaken/memory.json`
Defines memory-pipeline stall and offcore memory-response events for Alder Lake-N. Important symbols are `LD_HEAD.*` retirement stall classifiers, `MACHINE_CLEARS.MEMORY_ORDERING`, and DRAM/L3-miss `OCR.*` filters for code, data, RFO, and software prefetch traffic using `MSRIndex`/`MSRValue`. Integration role is to supply both raw bottleneck counters and detailed offcore source attribution for higher-level metrics and perf event selection. Risks: several `OCR.*.L3_MISS_LOCAL` entries are aliases of `L3_MISS`, so locality semantics are weaker than the names suggest; offcore filter values are brittle ABI-like constants. Study notes: `LD_HEAD` events partition retirement stalls into load, pagewalk, store-address, and other causes, which pairs directly with the “info bottleneck” metrics.
