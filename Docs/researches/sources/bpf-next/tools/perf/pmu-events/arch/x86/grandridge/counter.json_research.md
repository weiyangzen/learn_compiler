# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/counter.json

Source group: `group-004484-f4270c51b459`
Grouped report: `Docs/researches/groups/group-004484-f4270c51b459_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/grandridge/counter.json`
Describes PMU capacity for both core and uncore units on Grand Ridge: `core` has 3 fixed/8 generic, while `B2CMI`, `CHA`, `IMC`, `IIO`, `IRP`, `PCU`, and `CHACMS` expose 4 generic counters each. This file underpins the metric file’s uncore formulas; a visible maintenance risk is heterogeneous JSON typing, since `PCU.CountersNumGeneric` is numeric `4` while most others are strings.
