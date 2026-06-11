# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemep/pipeline.json

Source group: `group-004512-1ab143f3481b`
Grouped report: `Docs/researches/groups/group-004512-1ab143f3481b_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemep/pipeline.json`
Defines Nehalem EP pipeline and execution PMU events as a JSON array of perf event descriptors. It covers arithmetic (`ARITH.*`), branch decode/execute/mispredict/retire (`BR_*`, `BPU_*`, `BACLEAR*`), clocks (`CPU_CLK_UNHALTED.*`), decode/queue/LSD behavior (`ILD_STALL.*`, `INST_*`, `LSD.*`), machine clears, RAT/resource stalls, SIMD retire classes, and uop issue/execute/retire paths.

Important schema fields are `EventName`, `EventCode`, `UMask`, `Counter`, and tuning/control fields such as `CounterMask`, `EdgeDetect`, `Invert`, `AnyThread`, `PEBS`, and `SampleAfterValue`. A few entries use fixed counters instead of programmable ones (`CPU_CLK_UNHALTED.REF`, `CPU_CLK_UNHALTED.THREAD`, `INST_RETIRED.ANY`), so the file mixes abstract event naming with hardware counter-placement constraints.

Integration role: this is architecture/model-specific input data under `tools/perf/pmu-events`, so it is effectively a declarative event catalog for Nehalem EP pipeline analysis. Dependencies are the shared JSON key conventions visible in the file and the underlying x86 PMU semantics encoded by `EventCode`/`UMask`/PEBS flags.

Risks: the file is large and repetition-heavy, so copy/paste drift is plausible. There are visible spelling/label issues (`BPU_CLEARS.EARLY` description says “Prediciton”; `BR_MISP_EXEC.DIRECT_NEAR_CALL` description says “non call branches executed” while the name says near call), and those can mislead users even if encodings are correct. Study note: the most important clusters are branch behavior, stall attribution, and uop lifecycle events; read them as families sharing one `EventCode` with different `UMask` slices.
