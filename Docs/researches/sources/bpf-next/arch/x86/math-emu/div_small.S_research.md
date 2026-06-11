# Research: sources/bpf-next/arch/x86/math-emu/div_small.S

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/math-emu/div_small.S`
- Purpose: Divides a 64-bit integer in memory by a 32-bit integer and returns the remainder.
- Important symbols: `FPU_div_small`.
- Dependencies/integration: Used by emulator big-integer/fixed-point paths; depends on the shared stack-frame macros in `fpu_emu.h`.
- Risks/study notes: Mutates the input 64-bit value in place. The two-step `divl` sequence makes the quotient/remainder flow straightforward to trace.
