# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/cache.json

Source group: `group-004465-d798b3b51185`
Grouped report: `Docs/researches/groups/group-004465-d798b3b51185_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/cache.json`
- Purpose: raw memory/cache/offcore PMU event definitions for Broadwell, including core cache hierarchy events, PEBS-capable memory-source events, and the large `OFFCORE_RESPONSE` programming matrix.
- Important schema fields are `EventName`, `EventCode`, `UMask`, `Counter`, plus optional `CounterMask`, `AnyThread`, `PEBS`, `Data_LA`, `Errata`, `MSRIndex`, and `MSRValue`.
- Important symbols/configuration:
  - Core hierarchy events: `L1D.REPLACEMENT`, `L1D_PEND_MISS.*`, `L2_RQSTS.*`, `L2_LINES_*`, `LONGEST_LAT_CACHE.*`.
  - Retired memory-source events: `MEM_LOAD_UOPS_RETIRED.*`, `MEM_LOAD_UOPS_L3_HIT_RETIRED.*`, `MEM_LOAD_UOPS_L3_MISS_RETIRED.LOCAL_DRAM`, `MEM_UOPS_RETIRED.*`.
  - Offcore queue/latency events: `OFFCORE_REQUESTS.*`, `OFFCORE_REQUESTS_OUTSTANDING.*`, `OFFCORE_REQUESTS_BUFFER.SQ_FULL`.
  - MSR-programmed filters: `OFFCORE_RESPONSE.*` use paired event codes `0xB7, 0xBB` with explicit `MSRIndex`/`MSRValue`.
- Dependencies/integration:
  - This file is a direct input to `bdw-metrics.json`; many memory and coherence metrics use these event names verbatim.
  - `OFFCORE_RESPONSE` entries are binary-tooling relevant because they encode extra match criteria in dedicated MSRs, not just normal event select fields.
- Risks:
  - Broadwell errata are explicitly attached to several events (`BDM100`, `BDE70`, `BDM76`, `BDM35`), so consumers must treat these as architecture-qualified, not universally trustworthy counters.
  - The `OFFCORE_RESPONSE` matrix is highly repetitive; schema or copy/paste mistakes would be hard to spot.
  - Scope differs across entries: some are per-thread, some `AnyThread`, some PEBS/data-source qualified, some queue occupancy over cycles.
  - Similar names with different semantics (`REQUESTS`, `OUTSTANDING`, `RETIRED`, `RESPONSE`) can be confused in metric formulas.
- Study notes: separate the file into three buckets when reading: cache hierarchy traffic, retired load/store source attribution, and offcore/MSR-filtered response classification.
