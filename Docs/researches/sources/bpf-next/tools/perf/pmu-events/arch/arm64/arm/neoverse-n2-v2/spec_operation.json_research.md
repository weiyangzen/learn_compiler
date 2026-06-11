# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/spec_operation.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/spec_operation.json`
Purpose: N2-v2 speculative operation taxonomy. It extends N1 with explicit `OP_SPEC` and `ASE_INST_SPEC`, while otherwise covering branches, memory classes, exclusives, SIMD/FP/crypto, and barriers. Integration feeds both operation-mix and topdown wasted-work metrics; risk is mixed instruction-level and micro-op-level counters in one namespace.
