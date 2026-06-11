# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a78/instruction.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-a78/instruction.json`
Purpose: A78 instruction and micro-op-facing event list. New important symbols are `OP_RETIRED` and `OP_SPEC`, enabling micro-op based metrics in addition to retired/speculative instruction classes. Integration role is broader topdown-style analysis; study risk is mixing instruction and micro-op units in one file.
