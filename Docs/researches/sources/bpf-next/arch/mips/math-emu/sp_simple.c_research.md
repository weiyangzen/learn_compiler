# Research: sources/bpf-next/arch/mips/math-emu/sp_simple.c

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/math-emu/sp_simple.c`
- Purpose: ABS and NEG implementations, with IEEE754-2008 direct-bit behavior or legacy arithmetic emulation fallback.
- Important symbols: `ieee754sp_neg()`, `ieee754sp_abs()`.
- Dependencies/integration: depends on `ieee754_csr.abs2008`; legacy mode temporarily forces `FPU_CSR_RD` and uses `ieee754sp_add/sub`.
- Risks: legacy behavior mutates `ieee754_csr.rm` transiently, so correctness assumes no reentrancy on the same thread state.
- Study notes: this file shows the mode split between IEEE754-2008 and older MIPS behavior clearly.
