# Research: sources/bpf-next/arch/x86/math-emu/reg_round.S

Source group: `group-000948-74ab33d3e9d1`
Grouped report: `Docs/researches/groups/group-000948-74ab33d3e9d1_research.md`

## `sources/bpf-next/arch/x86/math-emu/reg_round.S`
Purpose: core rounding engine used by arithmetic assembly and callable from C as `FPU_round()`. Important symbols: entrypoints `FPU_round`, `fpu_reg_round`, `fpu_Arith_exit`, precision-control branches for 24/53/64 bits, lost-bits bookkeeping (`FPU_bits_lost`), denormal handling (`FPU_denormal`), and exception/set-precision helpers. Dependencies/integration: this is the shared exit path for add/sub/mul/div/sqrt assembly; it consumes significand in `%eax:%ebx` plus extension `%edx`, control word, sign, and destination `FPU_REG`. Risks: extremely stateful control flow with masked/unmasked underflow, 486-quirk conditionals, and dual C/jump entry contracts; any register or stack convention mismatch breaks multiple arithmetic ops at once.
