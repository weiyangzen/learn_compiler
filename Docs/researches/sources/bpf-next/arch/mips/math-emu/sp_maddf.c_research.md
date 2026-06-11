# Research: sources/bpf-next/arch/mips/math-emu/sp_maddf.c

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/math-emu/sp_maddf.c`
- Purpose: fused multiply-add family for SP: `MADDF`, `MSUBF`, `MADD`, `MSUB`, `NMADD`, `NMSUB`.
- Important symbols: private `_sp_maddf()`, flag enum use `MADDF_NEGATE_PRODUCT`, `MADDF_NEGATE_ADDITION`, public wrappers.
- Dependencies/integration: widens product/addend mantissas into 64-bit temporaries, uses `XSPSRS64`, shared classification macros, and `ieee754sp_format()`.
- Risks: wrapper mapping is subtle; `ieee754sp_nmsub()` passes only `MADDF_NEGATE_PRODUCT`, same as `msubf()`, so semantics rely on naming conventions outside this file. Special cases around infinities and signed zero are manually encoded.
- Study notes: this is one of the densest SP operators because it performs full product-plus-add alignment in widened precision.
