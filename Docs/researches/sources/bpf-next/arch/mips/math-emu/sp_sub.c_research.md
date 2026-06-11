# Research: sources/bpf-next/arch/mips/math-emu/sp_sub.c

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/math-emu/sp_sub.c`
- Purpose: single-precision subtraction.
- Important symbols: `ieee754sp_sub()`.
- Dependencies/integration: nearly parallel to `sp_add.c`, but with explicit sign inversion of `y` and subtraction-specific special cases.
- Risks: zero result sign depends on rounding mode and operand signs. There is an in-place `SPSIGN(y) ^= 1` fast path when subtracting from zero.
- Study notes: useful to compare with `sp_add.c` to see how infinity and signed-zero cases differ.
