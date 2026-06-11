# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/memory.json

Source group: `group-004470-8a529cd73520`
Grouped report: `Docs/researches/groups/group-004470-8a529cd73520_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/memory.json`
Purpose: BroadwellX memory/transactional-memory/raw latency event definitions, especially TSX/HLE/RTM abort taxonomy, misalignment, machine clears from memory ordering, load-latency PEBS thresholds, and LLC-miss offcore response filters.

Important symbols/configuration:
- TSX/HLE families: `HLE_RETIRED.*`, `RTM_RETIRED.*`, `TX_EXEC.MISC*`, `TX_MEM.*`.
- Memory-ordering clear: `MACHINE_CLEARS.MEMORY_ORDERING`.
- Load-latency sampling: `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_{4,8,16,32,64,128,256,512}` with `MSRIndex 0x3F6`, threshold `MSRValue`, `PEBS: 2`, and counter restriction to `3`.
- Split access signals: `MISALIGN_MEM_REF.LOADS/STORES`.
- Numerous `OFFCORE_RESPONSE.*.LLC_MISS.*` entries encode local/remote DRAM and remote cache outcomes via MSR filters.

Dependencies:
- `bdx-metrics.json` uses several offcore-response names for false sharing, remote/local memory, bandwidth, and store-latency heuristics.
- TSX-related raw events are available here even though the shown metric file only lightly exposes transactional behavior.

Integration role:
- Extends cache/offcore coverage into miss destination classification and transactional-memory diagnosis.
- Provides thresholded PEBS latency hooks rather than direct average-latency formulas.

Risks:
- Many PEBS load-latency events carry errata (`BDM100`, `BDM35`) and are limited to counter 3.
- TSX/HLE events are specialized and easy to misinterpret as abort causes rather than executed abort-condition classes.
- Offcore miss classification again relies on exact MSR encodings and compatible scheduling.

Study notes:
- This file is two distinct domains: TSX diagnostics and memory-latency/offcore-miss classification.
- The load-latency threshold events are useful for latency distribution sampling, not exact average latency alone.
