# Research: sources/bpf-next/arch/mips/math-emu/sp_add.c

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/math-emu/sp_add.c`
- Purpose: single-precision addition with full class dispatch, denormal normalization, alignment, sign-aware add/subtract, and final rounding/packing.
- Important symbols: `ieee754sp_add()`.
- Dependencies/integration: relies on `CLPAIR()`, `SPDNORM*`, `XSPSRS()`, `ieee754sp_nanxcpt()`, `ieee754sp_zero()`, `ieee754sp_format()`.
- Risks: zero-sign results depend on rounding mode; NaN precedence is hand-enumerated. Alignment and normalization logic is macro-heavy and sensitive to off-by-one shifts.
- Study notes: structure is representative of classic software-FPU operators.
