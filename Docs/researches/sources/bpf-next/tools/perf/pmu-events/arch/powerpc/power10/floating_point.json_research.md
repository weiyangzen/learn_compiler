# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/floating_point.json

Source group: `group-004451-e858edde4d52`
Grouped report: `Docs/researches/groups/group-004451-e858edde4d52_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/floating_point.json`
Captures POWER10 floating-point completion events, split by flop count, scalar/vector, FMA/non-FMA, precision, and math/non-math groupings. Important symbols are `PM_FLOP_CMPL` as a broad umbrella and the more exact `PM_1FLOP_CMPL`, `PM_2FLOP_CMPL`, `PM_4FLOP_CMPL`, `PM_8FLOP_CMPL`, `PM_FMA_CMPL`, plus scalar/vector and SP/DPP classifiers. Dependencies are POWER10 PMU encodings and the user understanding that some events count instructions while others count effective flops. Integration role is performance analysis for FP-heavy workloads. Risk is the description on `PM_FLOP_CMPL`: it counts instruction completions across multiple flop widths, so using it as a total flop count is wrong. Study note: use the width-specific events when deriving FLOP/s.
