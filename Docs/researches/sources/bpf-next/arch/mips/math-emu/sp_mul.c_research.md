# Research: sources/bpf-next/arch/mips/math-emu/sp_mul.c

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/math-emu/sp_mul.c`
- Purpose: single-precision multiplication.
- Important symbols: `ieee754sp_mul()`.
- Dependencies/integration: class dispatch plus manual 16x16 partial-product multiplication to build a 32-bit high product with sticky bit, then `ieee754sp_format()`.
- Risks: integer multiplication is hand-expanded rather than using wider native multiply, likely for portability/older compiler reasons. Product normalization depends on signed test of `rm`.
- Study notes: unlike FMA, this path stays in 32-bit intermediates after aligning mantissas to the top of the word.
