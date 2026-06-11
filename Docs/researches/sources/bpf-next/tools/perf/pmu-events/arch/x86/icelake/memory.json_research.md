# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/memory.json

Source group: `group-004493-66af7ff00741`
Grouped report: `Docs/researches/groups/group-004493-66af7ff00741_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/memory.json`
- Purpose: Ice Lake memory/offcore/transactional event table focused on L3-miss stall states, offcore response filters, memory-latency sampling, HLE/RTM retirement, and TSX abort causes.
- Important symbols: `CYCLE_ACTIVITY.{CYCLES_L3_MISS,STALLS_L3_MISS}`, `MACHINE_CLEARS.MEMORY_ORDERING`, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` with `Data_LA: 1` and `MSRIndex: 0x3F6`, broad `OCR.*` filter families with paired `EventCode: 0xB7, 0xBB` and `MSRIndex: 0x1a6,0x1a7`, `OFFCORE_REQUESTS.L3_MISS_DEMAND_DATA_RD`, `OFFCORE_REQUESTS_OUTSTANDING.CYCLES_WITH_L3_MISS_DEMAND_DATA_RD`, `HLE_RETIRED.*`, `RTM_RETIRED.*`, `TX_EXEC.*`, and `TX_MEM.*`.
- Dependencies: `icl-metrics.json` consumes some of these directly for memory, synchronization, store, and machine-clear analysis; the OCR entries also complement `other.json`’s `ANY_RESPONSE` variants.
- Integration role: this file supplies the programmable offcore filters and transaction counters that core TMA metrics cannot express with architectural fixed events alone; it is especially relevant for latency/bandwidth attribution beyond private caches.
- Risks: offcore events require correct extra-MSR programming and paired event-code handling; several `DRAM` and `LOCAL_DRAM` entries are identical here, so tooling must rely on the encoded filter rather than the name alone; TSX/HLE events are hardware-feature dependent and can exist in data files even when disabled on a given platform.
- Study notes: distinguish three families here: thresholded load-latency samplers, offcore response classifiers (`OCR.*`), and transactional outcome/abort counters. They serve very different consumers even though they share the same JSON schema.
