# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a77/instruction.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a77/instruction.json`
Purpose: A77 instruction/operation class aliases. Important groups are retired control-flow events, exclusives, load/store, integer DP, SIMD/FP, crypto, barriers, and release/acquire operations. Integration is the instruction-side source for perf operation-mix reporting; risk is no local descriptions and no explicit `OP_*` micro-op counters yet.
