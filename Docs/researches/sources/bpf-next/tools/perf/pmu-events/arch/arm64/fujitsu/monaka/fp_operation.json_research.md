# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/fp_operation.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/fp_operation.json`
This is Monaka’s broad floating-point taxonomy: three raw custom events (`FP_MV_SPEC`, `FP_LD_SPEC`, `FP_ST_SPEC`) plus a large `ArchStdEvent` surface for ASE/SVE FP classes, precision splits, divide/sqrt/FMA/mul/addsub, reductions, BF16/FP8 minimum-type counters, and fixed vs scalable op counts. It feeds operation-mix and arithmetic-intensity analysis and depends heavily on generic ARMv9 event semantics. Main risk is semantic mismatch between instruction-counting intuition and lane-weighted operation counters, especially for `*_OPS_SPEC` events and the BF16/FP8 families.
