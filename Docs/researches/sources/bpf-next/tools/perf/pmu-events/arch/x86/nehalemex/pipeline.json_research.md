# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemex/pipeline.json

Source group: `group-004512-1ab143f3481b`
Grouped report: `Docs/researches/groups/group-004512-1ab143f3481b_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemex/pipeline.json`
Defines Nehalem EX pipeline/execution PMU events and is structurally almost identical to the Nehalem EP pipeline file. It covers arithmetic, branch execution and retirement, clocking, decode/LSD/queue behavior, machine clears, RAT/resource stalls, SSE retire classes, and full uop issue/execute/retire accounting.

Important configuration patterns are the same core schema fields: `EventCode`, `UMask`, `Counter`, `CounterMask`, `EdgeDetect`, `Invert`, `AnyThread`, `PEBS`, and `SampleAfterValue`. Fixed counters are used for thread/reference clocks and retired instructions, while some uop events use `AnyThread` to expose core-wide behavior rather than per-thread behavior.

Integration role: main Nehalem EX execution/pipeline catalog within the perf pmu-events tree. It depends on the same shared event-schema conventions as the EP variant and pairs naturally with Nehalem EX cache/frontend/virtual-memory subsets.

Risks mirror the EP file: repetition invites copy/paste mistakes, and there are visible wording inconsistencies such as `BR_MISP_EXEC.DIRECT_NEAR_CALL` described as “non call branches executed.” Study note: if comparing EP and EX support, this file suggests strong reuse of the same event taxonomy, so differences may be in surrounding files rather than here.
