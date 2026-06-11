# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemep/cache.json

Source group: `group-004511-8a197fe4d08f`
Grouped report: `Docs/researches/groups/group-004511-8a197fe4d08f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemep/cache.json`
Purpose: large Nehalem-EP cache/memory hierarchy PMU table covering L1/L2 activity, longest-latency cache, retired memory ops, and an extensive `OFFCORE_RESPONSE.*` matrix.

Important symbols/configuration: local cache events use traditional `EventCode`/`UMask` pairs for L1D, L1I, L2 requests/transactions, writebacks, locks, and prefetches. Precise memory events use `PEBS`, sometimes `MSRIndex`/`MSRValue` threshold programming (`MEM_INST_RETIRED.LATENCY_ABOVE_THRESHOLD_*`). `OFFCORE_RESPONSE.*` entries all share `EventCode: 0xB7`, fixed `Counter: "2"`, and are differentiated by `MSRValue` bitmasks selecting request and response filters.

Dependencies/integration role: this is both a cache hierarchy event list and the main binary-tooling specification for offcore response filter programming on Nehalem-EP. It is central to memory-source attribution.

Risks: the offcore matrix is easy to misuse because semantics live mostly in `MSRValue`, not just in the event name. Counter availability is constrained: many offcore events are counter-2-only, and latency-threshold PEBS events are counter-3-only. Similar names differ only by request class (`ANY_DATA`, `ANY_IFETCH`, `DATA_IN`, `PF_DATA_RD`, etc.), so filter mistakes can silently distort analyses.

Study notes: split this file into three conceptual blocks: on-core cache events, PEBS retired-memory events, and `OFFCORE_RESPONSE` filters. The offcore block is best studied as request-selector bits crossed with response-location bits.
