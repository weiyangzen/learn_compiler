# Research: sources/bpf-next/arch/mips/math-emu/ieee754sp.c

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/math-emu/ieee754sp.c`
- Purpose: SP equivalent of `ieee754dp.c`: classification, sNaN handling, rounding, and packing.
- Important symbols: `ieee754sp_class()`, `ieee754sp_nanxcpt()`, `ieee754sp_format()`, private `ieee754sp_get_rounding()`.
- Dependencies/integration: uses `SP_*` constants/macros, CSR state, and shared exception helpers.
- Risks: all SP operators rely on `ieee754sp_format()` for correct edge behavior; mistakes here would be global. `nod` mode can turn tiny results into signed zero/min normal depending on rounding mode.
- Study notes: compare directly with DP version; logic is structurally parallel.
