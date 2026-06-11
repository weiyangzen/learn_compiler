# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemep/memory.json

Source group: `group-004511-8a197fe4d08f`
Grouped report: `Docs/researches/groups/group-004511-8a197fe4d08f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemep/memory.json`
Purpose: Nehalem-EP memory-focused subset of the `OFFCORE_RESPONSE.*` space, specifically DRAM and LLC-miss derived aliases.

Important symbols/configuration: every entry is `EventCode: 0xB7`, `Counter: "2"`, `UMask: "0x1"`, with `MSRIndex: "0x1A6"` and an `MSRValue` choosing DRAM-only or any-LLC-miss response filters. Families mirror the broader request taxonomy: `ANY_DATA`, `ANY_IFETCH`, `ANY_REQUEST`, `ANY_RFO`, `COREWB`, `DATA_IFETCH`, `DATA_IN`, `DEMAND_*`, `PF_*`, `PREFETCH`, `OTHER`.

Dependencies/integration role: this file is a curated memory-attribution layer over the larger offcore-response machinery. It narrows analysis to DRAM residency and LLC misses.

Risks: these are aliases over programmable MSR filter values, so correctness depends on the consumer honoring `MSRIndex`/`MSRValue`. Because all events share counter 2, multiplexing pressure is inherent. “ANY_DRAM” and “ANY_LLC_MISS” are not equivalent: the former is response-location filtered, the latter includes all miss destinations.

Study notes: best understood as a reduced view of the offcore matrix optimized for memory hierarchy questions rather than cache-hit taxonomy.
