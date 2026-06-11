# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/sve.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/sve.json`
This is a pure alias file for A64FX SVE/SIMD-related architected events such as `SIMD_INST_RETIRED`, `SVE_INST_RETIRED`, `UOP_SPEC`, `SVE_MATH_SPEC`, load/store classes, and fixed/scalable FP op counters. It depends entirely on external `ArchStdEvent` definitions rather than local raw encodings, so its integration role is to declare that A64FX supports those standard names in `perf`. Main risk is interpretability: there are no local descriptions or corrections here, so semantics come wholly from the generic ARM PMU definitions.
