# Research: sources/bpf-next/arch/x86/math-emu/fpu_arith.c

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/math-emu/fpu_arith.c`
- Purpose: Thin opcode handlers for x87 register-register arithmetic and pop variants.
- Important symbols: `fadd__`, `fmul__`, `fsub__`, `fsubr_`, `fdiv__`, `fdivr_`, destination-to-`st(i)` variants, and popping forms like `faddp_`, `fdivp_`.
- Dependencies/integration: Dispatches into `FPU_add()`, `FPU_mul()`, `FPU_sub()`, `FPU_div()` and manipulates stack via `FPU_pop()`.
- Risks/study notes: Almost all semantics are delegated, so the important thing here is operand routing and whether a pop happens only on nonnegative return status.
