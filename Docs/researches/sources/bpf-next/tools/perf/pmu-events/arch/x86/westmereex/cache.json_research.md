# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereex/cache.json

Source group: `group-004534-c4f6c9caadac`
Grouped report: `Docs/researches/groups/group-004534-c4f6c9caadac_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereex/cache.json`
- Purpose: Westmere-EX core PMU event table for cache hierarchy, load/store retirement, offcore traffic, queueing, and latency-oriented memory analysis. This is declarative input for `perf` PMU-events generation, not executable code.
- Important fields/config: most records use `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`. Specialized records add `PEBS`, `MSRIndex`, `MSRValue`, `CounterMask`, `EdgeDetect`, and `Invert`, which means the schema supports precise sampling, MSR-programmed filters, and occupancy/cycle-style derived encodings.
- Important event families: `L1D_*`, `L1I.*`, `L2_*`, `LONGEST_LAT_CACHE.*`, `MEM_INST_RETIRED.*LATENCY_ABOVE_THRESHOLD_*`, `MEM_LOAD_RETIRED.*`, `MEM_UNCORE_RETIRED.*`, `OFFCORE_REQUESTS*`, `OFFCORE_RESPONSE.*`, `SQ_MISC.*`, `STORE_BLOCKS.*`. The `MEM_INST_RETIRED.LATENCY_ABOVE_THRESHOLD_*` series is notable because it binds latency thresholds through `MSRIndex: 0x3F6`.
- Dependencies/integration role: tightly coupled to Intel Westmere-EX PMU encodings and to perf’s JSON loader. `OFFCORE_RESPONSE.*` entries depend on programming `MSR 0x1A6`; PEBS-tagged events depend on precise-event support; counter restrictions like `Counter: "2"` or `"3"` constrain schedulability against the hardware PMU.
- Risks: this file is heavily repetitive and manually encoded, so wrong `MSRValue`, `UMask`, or counter affinity would silently mismeasure. There is visible overlap in subject matter with `memory.json`; the distinction appears organizational rather than structural, so consumers must avoid assuming categories are mutually exclusive.
- Study notes: focus first on the pattern language. `OFFCORE_RESPONSE.<request class>.<response class>` names correspond to a request-mask plus response-mask packed into `MSRValue`; occupancy-style events often pair a raw count with a `_NOT_EMPTY` variant using `CounterMask: "1"`.
