# Research: sources/bpf-next/arch/x86/math-emu/reg_constant.h

Source group: `group-000948-74ab33d3e9d1`
Grouped report: `Docs/researches/groups/group-000948-74ab33d3e9d1_research.md`

## `sources/bpf-next/arch/x86/math-emu/reg_constant.h`
Purpose: public declarations for shared constant `FPU_REG` values. Important symbols: externs for `CONST_1`, `CONST_PI`, `CONST_PI2`, `CONST_PI2extra`, `CONST_PI4`, `CONST_Z`, `CONST_INF`, `CONST_QNaN`, and also `CONST_PINF`/`CONST_MINF`. Dependencies/integration: included by arithmetic and load/store code needing canonical zero/NaN/infinity constants. Risks/study note: `CONST_PINF` and `CONST_MINF` are declared here but not defined in the provided subset, so any use must come from elsewhere or this header is broader than this file set.
