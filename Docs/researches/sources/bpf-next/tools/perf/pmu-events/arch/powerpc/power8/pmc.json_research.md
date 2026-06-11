# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power8/pmc.json

Source group: `group-004453-574b84ab7389`
Grouped report: `Docs/researches/groups/group-004453-574b84ab7389_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power8/pmc.json`
- Purpose: PMU control/meta event table rather than workload-behavior counters. It defines overflow, rewind, saved-threshold, PURR/SPURR, suspend, and threshold-exception events.
- Important symbols/configuration: `PM_PMC{1..6}_OVERFLOW`, `PM_PMC{2,4}_REWIND`, `PM_PMC{2,4}_SAVED`, `PM_RUN_PURR`, `PM_RUN_SPURR`, `PM_SUSPENDED`, `PM_THRESH_MET`, `PM_THRESH_NOT_MET`, and multiple `PM_THRESH_EXC_*` thresholds.
- Dependencies: this file is adjacent PMU plumbing for the same Power8 event namespace. It is not visibly referenced by the derived metrics in the prompt, but it is relevant to sampling, threshold-based counting, and counter control.
- Integration role: exposes bookkeeping and threshold infrastructure needed by low-level perf tooling, especially when configuring counters, interpreting overflows, or working with thresholded/rewind behavior.
- Risks: semantics are less workload-obvious than the other files, so misuse is likely without PMU knowledge. There is also at least one visible description anomaly: `PM_THRESH_EXC_64` has a `BriefDescription` that does not match the threshold family.
- Study notes: treat this file as PMU machinery, not performance analysis content. The key distinction is between real countable workload events and meta-events that describe how the counters themselves behaved.
