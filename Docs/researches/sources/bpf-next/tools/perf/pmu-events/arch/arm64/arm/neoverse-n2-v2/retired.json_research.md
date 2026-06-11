# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/retired.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/retired.json`
Purpose: N2-v2 retired-event file. It matches N1 but adds `OP_RETIRED`, enabling retired micro-op based calculations. Integration is stronger topdown support; study note is that `OP_RETIRED` counts micro-operations per commit cycle, not architected instructions.
