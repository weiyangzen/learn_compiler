# Research: sources/bpf-next/arch/x86/math-emu/reg_mul.c

Source group: `group-000948-74ab33d3e9d1`
Grouped report: `Docs/researches/groups/group-000948-74ab33d3e9d1_research.md`

## `sources/bpf-next/arch/x86/math-emu/reg_mul.c`
Purpose: high-level multiply dispatcher for one stack register times another operand, including denormals/zero/infinity/NaN handling. Important symbol: `FPU_mul()`, which delegates normal math to `FPU_u_mul()` and rewrites destination tag/sign. Dependencies/integration: uses stack register accessors, `FPU_Special()`, `denormal_operand()`, `CONST_Z`, and `real_2op_NaN()`. Risks: destination register is also a source, so `saved_sign` restoration on failure matters; zero-times-infinity invalid handling and denormal exception precedence are easy compatibility traps.
