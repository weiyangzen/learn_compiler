# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/uncore-interconnect.json

Source group: `group-004525-9f3e5907d646`
Grouped report: `Docs/researches/groups/group-004525-9f3e5907d646_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylake/uncore-interconnect.json`
- Purpose: raw ARB interconnect / memory-controller tracker events for Skylake uncore request traffic and occupancy.
- Important fields: `Unit: "ARB"` selects the PMU block; `CounterMask` is used for cycle-presence style events; `PerPkg: "1"` makes all of these package-scoped.
- Key symbols/configuration: `UNC_ARB_TRK_REQUESTS.*` counts request allocations; `UNC_ARB_COH_TRK_REQUESTS.ALL` isolates coherent tracker allocations; `UNC_ARB_TRK_OCCUPANCY.*` measures outstanding intervals rather than completed transactions; `DATA_READ` and `DRD_DIRECT` share the same encoding, so one is effectively an alias.
- Dependencies: bandwidth and latency helpers in the metric file visibly rely on `UNC_ARB_TRK_REQUESTS.*`, `UNC_ARB_COH_TRK_REQUESTS.ALL`, and occupancy signals for normalization and parallelism estimates.
- Integration role: these events bridge core-visible LLC misses/offcore requests to package-level memory-controller pressure, enabling DRAM bandwidth, occupancy, and latency-style derived metrics.
- Risks: occupancy counters are not simple event counts; they represent per-cycle outstanding depth and need careful denominator choice. Counter availability is asymmetric (`Counter: "0"` for occupancy, `0,1` for requests), so naïve grouping can fail or multiplex.
- Study notes: distinguish “request count” from “occupancy sum” and from “cycles with at least one outstanding request.” Those three support throughput, average depth, and duty-cycle calculations respectively.
