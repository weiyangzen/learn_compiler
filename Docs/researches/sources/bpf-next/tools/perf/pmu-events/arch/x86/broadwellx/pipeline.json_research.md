# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/pipeline.json

Source group: `group-004471-5fe1ca7290ac`
Grouped report: `Docs/researches/groups/group-004471-5fe1ca7290ac_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/pipeline.json`

This file is a Broadwell X86 PMU event catalog for `perf` pipeline and execution analysis. It is pure data: a JSON array of event descriptors that encode model-specific hardware events, fixed-counter aliases, PEBS-capable variants, counter constraints, and qualifier bits used to program Intel performance counters.

Important symbols/configuration:
`EventName` is the primary identifier exported to tooling; `EventCode` and `UMask` form the core MSR programming tuple for programmable events. Optional fields such as `Counter`, `CounterMask`, `AnyThread`, `EdgeDetect`, `Invert`, `PEBS`, and `Errata` refine scheduling and interpretation. The file mixes fixed-counter events like `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, `CPU_CLK_UNHALTED.REF_TSC` with programmable-counter events such as `BR_*`, `CYCLE_ACTIVITY.*`, `RESOURCE_STALLS.*`, `UOPS_*`, and `UOPS_EXECUTED_PORT.*`. There are several alias-like pairs sharing encodings but differing in naming or wording, for example `CYCLES_L1D_MISS`/`CYCLES_L1D_PENDING`, `CYCLES_L2_MISS`/`CYCLES_L2_PENDING`, `STALLS_L1D_MISS`/`STALLS_L1D_PENDING`, and `CPU_CLK_THREAD_UNHALTED.*` vs `CPU_CLK_UNHALTED.*`.

Dependencies and integration role:
This data depends on the perf PMU-events ingestion path understanding the schema keys and converting them into runtime event definitions for Broadwell. It is ABI-relevant in the sense that downstream tooling expects stable event names and correct encodings; `perf stat`, metric generation, and PMU alias lookup would all consume this table. `Errata` and `PEBS` fields indicate dependence on CPU-specific caveats and precise-sampling support in the consumer.

Risks:
The file is dense and manually curated, so naming drift, duplicate encodings under multiple names, and inconsistent casing (`0x3c` vs `0x3C`, `0x4c` vs `0x4C`, `0xa2` vs `0xA2`) are maintenance hazards even if functionally equivalent. Some events omit fields that sibling entries include, such as `INST_RETIRED.ANY_P` lacking `UMask` while similar entries specify one; that may be intentional but should be validated by the loader’s defaults. Fixed-counter entries lack `EventCode`, so consumers must special-case them correctly. `AnyThread`, `CounterMask`, `Invert`, and `EdgeDetect` materially change semantics; incorrect parsing would silently produce wrong measurements.

Study notes:
The file is organized by performance-analysis domains rather than strict schema grouping: branch execution/retirement and misprediction, clock/unhalted time bases, memory-pending and stall cycles, front-end stalls (`ILD_STALL`, `LSD`), machine clears, load blocking, backend resource stalls, RS emptiness, execution-port utilization, and uop issue/execute/retire. For understanding Broadwell pipeline behavior, the most informative clusters are `BR_*` for control-flow quality, `CYCLE_ACTIVITY.*` and `RESOURCE_STALLS.*` for latency/backpressure, `UOPS_EXECUTED_PORT.*` for port pressure, and `UOPS_ISSUED`/`UOPS_RETIRED` for pipeline throughput.
