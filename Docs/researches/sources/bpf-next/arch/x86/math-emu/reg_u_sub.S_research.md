# Research: sources/bpf-next/arch/x86/math-emu/reg_u_sub.S

Source group: `group-000948-74ab33d3e9d1`
Grouped report: `Docs/researches/groups/group-000948-74ab33d3e9d1_research.md`

## `sources/bpf-next/arch/x86/math-emu/reg_u_sub.S`
Purpose: unsigned subtraction for normalized operands where `arg1 >= arg2`, with normalization and final rounding. Important symbols: `FPU_u_sub`, multi-range right shift of the smaller operand, subtraction including extension borrow, zero-result fast path, and left-normalization before `fpu_reg_round`. Dependencies/integration: used after higher-level compare/sign logic has already established operand ordering. Risks: the precondition that source 1 is larger is critical and only defended by PARANOID checks; sticky-bit handling across 64+ bit shifts is subtle and feeds later rounding behavior.
