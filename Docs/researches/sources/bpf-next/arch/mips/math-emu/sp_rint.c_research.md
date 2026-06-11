# Research: sources/bpf-next/arch/mips/math-emu/sp_rint.c

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/math-emu/sp_rint.c`
- Purpose: rounds a single-precision value to an integral floating-point value according to CSR rounding mode.
- Important symbols: `ieee754sp_rint()`.
- Dependencies/integration: clears exceptions, classifies/flushed operand, extracts round/sticky/odd bits, then converts back with `ieee754sp_flong()`.
- Risks: uses `COMPXDP` solely to get a 64-bit `xm` temporary while exploding an SP operand; this is intentional but non-obvious. Inexact exception is raised if any fractional residue exists.
- Study notes: result sign is restored after the integer-to-float reconstruction.
