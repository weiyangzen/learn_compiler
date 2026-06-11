# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/memory.json

Source group: `group-004467-c3a997a3cd64`
Grouped report: `Docs/researches/groups/group-004467-c3a997a3cd64_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellde/memory.json`
- Purpose: defines TSX/HLE/RTM transaction outcomes, machine clears due to memory ordering, latency-threshold PEBS load events, misalignment, and transaction-execution side conditions.
- Important fields: in addition to normal event fields, some events use `MSRIndex` and `MSRValue` to program latency thresholds (`MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` on counter `3`).
- Key symbols/configuration: `HLE_RETIRED.*`, `RTM_RETIRED.*`, `TX_EXEC.*`, `TX_MEM.*`, `MACHINE_CLEARS.MEMORY_ORDERING`, `MISALIGN_MEM_REF.*`, and thresholded `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`.
- Dependencies: complements `pipeline.json` machine-clear events and supports lock/contention or transactional-memory analysis; visible metrics file uses `MACHINE_CLEARS.*` more heavily than the explicit TSX counters.
- Integration role: exposes specialized memory-ordering and TSX diagnostics that raw perf users or future metrics can consume.
- Risks: TSX/HLE behavior is feature-dependent, latency-threshold events require extra MSR programming and specific counter placement, and several PEBS latency events list errata (`BDM100`, `BDM35`).
