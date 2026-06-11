# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/silvermont/counter.json

Source group: `group-004523-5e433b72b87d`
Grouped report: `Docs/researches/groups/group-004523-5e433b72b87d_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/silvermont/counter.json`
- Purpose: minimal PMU capability descriptor for Silvermont core counters.
- Important symbols/configuration: declares `Unit: "core"`, `CountersNumFixed: "4"`, and `CountersNumGeneric: "2"`.
- Dependencies: consumed by perf’s PMU metadata path rather than event alias resolution; downstream tooling can use it for scheduling constraints.
- Integration role: defines the hardware counter budget for the Silvermont model, informing multiplexing and fixed-counter event assignment.
- Risks: this file is tiny but high impact; any wrong counter count would distort event grouping feasibility.
- Study notes: fixed counter count of 4 matches the presence of fixed-event aliases elsewhere in the Silvermont set.
