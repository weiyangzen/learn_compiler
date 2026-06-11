# Research: sources/bpf-next/arch/x86/math-emu/reg_divide.c

Source group: `group-000948-74ab33d3e9d1`
Grouped report: `Docs/researches/groups/group-000948-74ab33d3e9d1_research.md`

## `sources/bpf-next/arch/x86/math-emu/reg_divide.c`
Purpose: high-level floating-point divide dispatcher for `FPU_REG` operands, handling x87 classes before delegating to core unsigned division. Important symbols: `FPU_div()`, flag bits like `DEST_RM`, `REV`, `LOADED`, and special-case helpers `arith_invalid()`, `FPU_divide_by_zero()`, `real_2op_NaN()`. Dependencies/integration: pulls operands from x87 stack or loaded memory form, uses `FPU_u_div()` for valid/denormal math, shared constants (`CONST_Z`), tag helpers, and exception helpers. Risks: flag-driven operand selection is subtle, especially for `LOADED` where `rm` is treated as a pointer cast; NaN routing differs depending on destination and reverse mode, so call-site flags are part of the ABI.
