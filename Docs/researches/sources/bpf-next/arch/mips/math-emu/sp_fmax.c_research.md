# Research: sources/bpf-next/arch/mips/math-emu/sp_fmax.c

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/math-emu/sp_fmax.c`
- Purpose: implements IEEE754-2008 `MAX` and `MAXA` for single precision.
- Important symbols: `ieee754sp_fmax()`, `ieee754sp_fmaxa()`.
- Dependencies/integration: uses class dispatch, sNaN quieting, and explicit sign/exponent/mantissa comparisons.
- Risks: tie-breaking rules are encoded manually and differ between `maxNum` and `maxNumMag`. Quiet-NaN policy prefers numbers over NaNs, except dual-qNaN returns left operand.
- Study notes: absolute-value variant compares exponent/mantissa without sign until final tie break.
