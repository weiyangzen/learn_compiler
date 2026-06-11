# Research: sources/bpf-next/arch/powerpc/math-emu/fctiw.c

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/math-emu/fctiw.c`
Converts double to 32-bit integer word using current rounding mode via `FP_TO_INT_D`, then stores the result in `frD[1]`. Very small wrapper around soft-fp conversion macros. Risk is entirely delegated to soft-fp semantics and caller-side FPSCR handling.
