# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/pipeline.json

Source group: `group-004498-5d7a2848e70c`
Grouped report: `Docs/researches/groups/group-004498-5d7a2848e70c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/pipeline.json`
- Purpose: core-pipeline PMU event catalog for Ivy Bridge, covering branch execution/retirement, clocks, cycle activity, decode stalls, uop issue/execute/retire, machine clears, load blocking, divider usage, and port dispatch.
- Important symbols/configuration: each object encodes a perf event name plus raw programming fields such as `EventCode`, `UMask`, optional `CounterMask`, `EdgeDetect`, `Invert`, `AnyThread`, `PEBS`, and counter placement like `0,1,2,3` vs `Fixed counter N`.
- Dependencies: metric/formula files can reference these names directly, especially topdown-style events such as `BR_MISP_RETIRED.*`, `CPU_CLK_UNHALTED.*`, `CYCLE_ACTIVITY.*`, `IDQ/RS/UOPS_*`, `RESOURCE_STALLS.*`, and `ARITH.FPU_DIV_ACTIVE`.
- Integration role: this is the base symbolic layer perf needs before derived metrics can express frontend/backend, branch, divider, and port-utilization behavior on Ivy Bridge.
- Risks: several entries are near-aliases with subtle semantics (`CPU_CLK_THREAD_UNHALTED.*` vs `CPU_CLK_UNHALTED.*`, `*_P` vs fixed counters, speculative `BR_*_EXEC` vs retired `BR_*_RETIRED`), so formulas can silently mix incompatible domains.
- Risks: precise-sampling constraints matter; `PEBS` events and fixed counters are not interchangeable with generic counter events, and `AnyThread` changes per-thread vs per-core interpretation.
- Study notes: treat this file as the architectural vocabulary for pipeline analysis; group it mentally into clocks, speculation, stalls, memory-related backend pressure, and execution-port pressure.
