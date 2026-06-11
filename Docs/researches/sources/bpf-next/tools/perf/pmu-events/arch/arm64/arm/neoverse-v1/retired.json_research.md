# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/retired.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/retired.json`
Purpose: V1 retired-event set. It matches N2-style coverage with `OP_RETIRED` added to the N1 retired branch/context/core counters. Integration is required for IPC and topdown retiring/bad-speculation formulas; risk is unit mismatch between instructions and micro-ops.
