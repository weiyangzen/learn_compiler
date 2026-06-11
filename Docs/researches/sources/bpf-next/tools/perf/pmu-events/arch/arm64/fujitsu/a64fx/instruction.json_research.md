# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/instruction.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/instruction.json`
This file defines A64FX instruction/operation classes, combining standard speculative and retired events with many A64FX-specific instruction-shape counters. Important symbols include standard entries like `INST_RETIRED`, `LD_SPEC`, `ASE_SPEC`, `BR_INDIRECT_SPEC` and custom events such as `DCZVA_SPEC`, `FP_MV_SPEC`, `PRD_SPEC`, `IEL_SPEC`, `IREG_SPEC`, `EFFECTIVE_INST_SPEC`, and pre/post-index counters. It integrates as the execution-taxonomy layer for A64FX, and the main risk is naming/description mismatch: several custom `*_SPEC` events are described as “architecturally executed,” so readers must not assume the suffix alone fully defines retirement semantics.
