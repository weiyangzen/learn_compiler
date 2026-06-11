# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-x2/instruction.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/cortex-x2/instruction.json`
Purpose: X2 instruction catalog with a major SVE/FP expansion. In addition to A78/X1 symbols, it adds `ASE_INST_SPEC`, `SVE_INST_SPEC`, predicate-shape counters, first-fault SVE loads, FP precision counters, and `ASE_SVE_INT{8,16,32,64}_SPEC`. Integration role is enabling vector/SVE operation-mix analysis; risk is that all semantics are name-based and consumers must distinguish instruction counts from op-class counters.
