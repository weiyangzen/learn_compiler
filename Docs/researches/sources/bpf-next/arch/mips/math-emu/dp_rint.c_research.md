# Research: sources/bpf-next/arch/mips/math-emu/dp_rint.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/math-emu/dp_rint.c`
Purpose: rounds a double to an integral double according to current rounding mode. It computes residue/round/sticky/odd, updates `IEEE754_INEXACT` when needed, converts through `ieee754dp_flong()`, and restores sign. Study note: unlike `tint/tlong`, this stays in floating-point format.
