# Research: sources/bpf-next/arch/mips/math-emu/ieee754.c

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/math-emu/ieee754.c`
- Purpose: defines the canonical single-precision and double-precision special-value tables used throughout the software FPU.
- Important symbols: `__ieee754dp_spcvals[]`, `__ieee754sp_spcvals[]`, initializer macros `xPCNST`, `DPCNST`, `SPCNST`.
- Dependencies/integration: layout must match `union ieee754dp`/`union ieee754sp` bitfields from `ieee754.h`; indices are consumed via macros like `ieee754sp_zero()`, `ieee754dp_inf()`.
- Risks: all special-case helpers depend on array ordering staying consistent with the `IEEE754_SPCVAL_*` constants in `ieee754.h`.
- Study notes: this file contains data only; policy comes from the header macros and CSR mode bits.
