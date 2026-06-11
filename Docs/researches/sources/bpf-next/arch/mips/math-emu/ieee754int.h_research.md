# Research: sources/bpf-next/arch/mips/math-emu/ieee754int.h

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/math-emu/ieee754int.h`
- Purpose: shared internal helpers/macros for SP and DP paths.
- Important symbols: `ieee754_clearcx()`, `ieee754_setcx()`, `ieee754_setandtestcx()`, `ieee754_class_nan()`, `COMP*` temp-variable macros, `EXPLODE*` classification macros, `FLUSH*` denormal-to-zero macros.
- Dependencies/integration: all arithmetic files depend on these macros to unpack operands and manage CSR exception state.
- Risks: heavy macro use hides control flow and mutates multiple locals implicitly; denormal flushing depends on `ieee754_csr.nod`.
- Study notes: `EXPLODE*` plus `CLPAIR()` is the dominant dispatch pattern across operators.
