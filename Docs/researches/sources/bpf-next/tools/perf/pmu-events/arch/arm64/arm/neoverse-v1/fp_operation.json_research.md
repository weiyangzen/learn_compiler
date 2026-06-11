# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/fp_operation.json

Source group: `group-004448-930e956bbce4`
Grouped report: `Docs/researches/groups/group-004448-930e956bbce4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/fp_operation.json`
Purpose: V1 FP operation file is intentionally narrow. It only defines `FP_SCALE_OPS_SPEC` and `FP_FIXED_OPS_SPEC`, exposing throughput-style FP op counts rather than precision-specific splits. Integration is for arithmetic-intensity metrics, not FP precision mix; risk is that users expecting `FP_HP/SP/DP_SPEC` will not find them here.
