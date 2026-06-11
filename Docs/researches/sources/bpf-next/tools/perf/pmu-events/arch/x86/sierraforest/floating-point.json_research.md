# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/floating-point.json

Source group: `group-004521-4732a0885e65`
Grouped report: `Docs/researches/groups/group-004521-4732a0885e65_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sierraforest/floating-point.json`
- Purpose: Sierra Forest floating-point/divider event catalog for both FLOP counting and instruction/uop characterization.
- Important symbols/configuration: key families are `ARITH.FPDIV_ACTIVE`, `FP_FLOPS_RETIRED.*`, `FP_INST_RETIRED.*`, `MACHINE_CLEARS.FP_ASSIST`, and `UOPS_RETIRED.FPDIV`. Deprecated aliases (`DP`, `SP`) are explicitly marked with `Deprecated: "1"`.
- Dependencies/integration role: standard core PMU data for perf. It enables both throughput-style FLOP accounting and pathology detection such as FP assists or divider occupancy.
- Risks: `FP_FLOPS_RETIRED.ALL` uses “default weighting” language but the JSON carries only an event/umask, so any higher-level FLOP weighting logic lives outside this file. Alias/deprecation pairs can also create duplicate names in downstream tooling if not filtered.
- Study notes: distinguish “operations” from “instructions” and from “uops.” `FP_FLOPS_RETIRED.*` is operation-oriented, `FP_INST_RETIRED.*` is instruction-shape oriented, and `UOPS_RETIRED.FPDIV`/`ARITH.FPDIV_ACTIVE` capture execution resource usage rather than software-visible instruction counts.
