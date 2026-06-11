# Research: sources/bpf-next/arch/x86/math-emu/reg_add_sub.c

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/math-emu/reg_add_sub.c`
- Purpose: Core addition/subtraction engine for register-register and register-loaded-data x87 operations.
- Important symbols: `FPU_add()`, `FPU_sub()`, internal `add_sub_specials()`.
- Dependencies/integration: Delegates normalized arithmetic to `FPU_u_add()`/`FPU_u_sub()`, special-case handling to NaN/denormal/exception helpers, and tag updates to `FPU_settagi()`.
- Risks/study notes: This file is where sign/exponent comparison decides whether the operation reduces to add or subtract. Special zero/infinity/NaN behavior is explicit and worth reading before the lower-level arithmetic kernels.
