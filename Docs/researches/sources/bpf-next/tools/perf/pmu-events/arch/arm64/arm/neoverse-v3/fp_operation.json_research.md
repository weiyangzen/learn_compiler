# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/fp_operation.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/fp_operation.json`
This file adds high-level floating-point operation classes for Neoverse V3. Important symbols are `FP_HP_SPEC`, `FP_SP_SPEC`, `FP_DP_SPEC`, plus scalable vs fixed-width aggregate counters `FP_SCALE_OPS_SPEC` and `FP_FIXED_OPS_SPEC`; these are later consumed by the V3 metrics formulas. Its role is to provide precision mix and arithmetic-intensity inputs, and the main risk is scope confusion because these are speculative-operation counters, not retired instructions or exact FLOP counts at the source level.
