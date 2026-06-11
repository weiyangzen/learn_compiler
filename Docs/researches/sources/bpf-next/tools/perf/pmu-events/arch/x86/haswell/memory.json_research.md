# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/memory.json

Source group: `group-004489-9d1fc6c87bd1`
Grouped report: `Docs/researches/groups/group-004489-9d1fc6c87bd1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/memory.json`
Defines raw Haswell memory-adjacent events, especially TSX/HLE/RTM transactional memory, machine clears from memory ordering, load-latency PEBS sampling, misaligned references, and a large set of filtered `OFFCORE_RESPONSE.*L3_MISS*` events.

Important configuration fields are `EventCode`, `UMask`, `Counter`, `PEBS`, `Data_LA`, `MSRIndex`, `MSRValue`, `Errata`, and `SampleAfterValue`. The `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` events are notable because they require `Counter: 3`, `PEBS: 2`, `Data_LA: 1`, and programming `MSR 0x3F6` with a latency threshold. The `OFFCORE_RESPONSE.*` entries are also special: they use paired event codes `0xB7, 0xBB` plus model-specific filter MSRs `0x1a6,0x1a7`.

Dependencies are mostly hardware/PMU rules rather than source includes. This file feeds higher-level metrics in [hsw-metrics.json](/home/sansha/Github/learn_compiler/sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/hsw-metrics.json), especially around memory-ordering nukes and offcore miss characterization.

Risks are high because many entries carry errata (`HSD65`, `HSD76`, `HSM26`, etc.), precise-sampling restrictions, and counter-placement constraints. Study notes: separate the file mentally into four blocks: HLE/RTM lifecycle counters, `TX_EXEC`/`TX_MEM` abort causes, latency-threshold PEBS loads, and filtered offcore miss responses.
