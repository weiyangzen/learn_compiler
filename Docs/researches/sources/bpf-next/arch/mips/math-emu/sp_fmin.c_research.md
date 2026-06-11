# Research: sources/bpf-next/arch/mips/math-emu/sp_fmin.c

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/math-emu/sp_fmin.c`
- Purpose: implements IEEE754-2008 `MIN` and `MINA` for single precision.
- Important symbols: `ieee754sp_fmin()`, `ieee754sp_fmina()`.
- Dependencies/integration: mirrors `sp_fmax.c` structure with opposite ordering/tie rules.
- Risks: zero-sign tie behavior is deliberate: `fmin` returns `-0` when either zero is negative, while `fmina` also uses explicit sign-based ties.
- Study notes: compare with `sp_fmax.c` to understand policy differences rather than arithmetic differences.
