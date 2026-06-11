# Research: sources/bpf-next/arch/mips/math-emu/dp_fmax.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/math-emu/dp_fmax.c`
Purpose: implements IEEE-754-2008 `MAX.D` and `MAXA.D`. It carefully prioritizes signaling NaNs, prefers numeric operands over quiet NaNs, then compares sign/exponent/mantissa (or absolute magnitude for `fmaxa`) to choose the result. Integration role is R6 scalar min/max support.
