# Research: sources/bpf-next/arch/x86/math-emu/reg_constant.c

Source group: `group-000948-74ab33d3e9d1`
Grouped report: `Docs/researches/groups/group-000948-74ab33d3e9d1_research.md`

## `sources/bpf-next/arch/x86/math-emu/reg_constant.c`
Purpose: defines built-in x87 constants and implements `fld1/fldpi/.../fldz` style constant loads. Important symbols: `MAKE_REG`, exported constants like `CONST_1`, `CONST_PI`, `CONST_Z`, `CONST_QNaN`, `CONST_INF`, helper `fld_const()`, and `constants_table[]` dispatched by `fconst()`. Dependencies/integration: uses emulator stack helpers (`push`, `FPU_settag0`, `FPU_stack_overflow`), rounding-control bits from `control_w.h`, and `clear_C1()` status handling. Risks: constant load rounding is encoded as small integer `adj` tweaks to `sigl`, so correctness depends on the claim that no carry/borrow is needed for these constants; `FPU_rm` is used as a direct table index, so illegal encodings rely on the sentinel `FPU_RC_illegal`.
