# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-dp/cache.json

Source group: `group-004532-0a21c2eb16fb`
Grouped report: `Docs/researches/groups/group-004532-0a21c2eb16fb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereep-dp/cache.json`

- Purpose: Westmere EP/DP raw cache, offcore, memory-retire, and store-block event catalog. It spans L1/L2 behavior, precise retired memory events, outstanding offcore requests, and a very large OFFCORE_RESPONSE filter matrix.
- Important symbols/configuration:
  - Core cache events cover `L1D.*`, `L1I.*`, `L2_*`, `LONGEST_LAT_CACHE.*`, `STORE_BLOCKS.*`, and `SQ_MISC.*`.
  - Precise events use `PEBS: "1"` or `PEBS: "2"`; thresholded latency events program `MSRIndex: 0x3F6` with different `MSRValue`s.
  - OFFCORE response events use paired event codes `0xB7, 0xBB` plus paired MSRs `0x1a6,0x1a7`; the real selector is the `MSRValue` bitmask encoded per request/response combination.
  - Outstanding request events are counter-0-only, with `CounterMask: "1"` variants for “not empty” cycle counting.
- Dependencies/integration:
  - This file is effectively the architecture-specific ABI for Westmere perf event names. Higher-level metrics or tools can compose from these symbolic names without hardcoding MSR masks.
  - `SampleAfterValue` values vary widely and encode intended sampling density per event class.
- Risks:
  - The OFFCORE_RESPONSE block is mechanically dense; name/MSR mismatches would be hard to detect manually.
  - There is a visible documentation/name swap around `PF_IFETCH` and `PF_RFO`: descriptions say one request type while `EventName` encodes the other, which is a concrete review risk.
  - Counter availability is uneven: many events are generic-counter-capable, but some are fixed to counter `0` or `3`, affecting schedulability.
  - PEBS threshold events depend on sideband MSR programming, so event-name compatibility alone is insufficient.
- Study notes:
  - Treat this as several subcatalogs in one file: cache-local events, precise retired memory events, outstanding offcore events, and OFFCORE_RESPONSE filter templates.
  - The OFFCORE_RESPONSE section is valuable for understanding perf’s encoding model for request/response matrices on older Intel CPUs.
