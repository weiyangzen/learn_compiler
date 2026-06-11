# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-x1/instruction.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-x1/instruction.json`
Purpose: X1 instruction event list. It matches A78’s richer set with `OP_RETIRED`/`OP_SPEC` plus retired branches and speculative operation classes. Integration is as the instruction source for operation-mix and topdown-style analysis; risk is mixed event units.
