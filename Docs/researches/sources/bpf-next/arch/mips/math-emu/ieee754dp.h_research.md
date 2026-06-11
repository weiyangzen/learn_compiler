# Research: sources/bpf-next/arch/mips/math-emu/ieee754dp.h

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/math-emu/ieee754dp.h`
- Purpose: internal DP constants/macros and DP constructors.
- Important symbols: `DP_EBIAS`, `DP_EMIN`, `DP_EMAX`, `DP_FBITS`, `DP_HIDDEN_BIT`, `XDPSRS`, `DPDNORMx`, `builddp()`.
- Dependencies/integration: includes `ieee754int.h`; macros are consumed by DP math and debug code.
- Risks: `assert(expr)` is a no-op, so mis-normalized intermediates are unchecked at runtime. Sticky-shift macros are critical and easy to misuse.
- Study notes: this is the low-level encoding contract for all DP routines.
