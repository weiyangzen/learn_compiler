# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/fp_operation.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/fp_operation.json`
Purpose: N2-v2 floating-point precision and scaling event set. It introduces `FP_HP_SPEC`, `FP_SP_SPEC`, `FP_DP_SPEC`, `FP_SCALE_OPS_SPEC`, and `FP_FIXED_OPS_SPEC`. Integration supports precision-mix and arithmetic-intensity metrics; risk is that these are speculative-op counters, not retired FP instruction counts.
