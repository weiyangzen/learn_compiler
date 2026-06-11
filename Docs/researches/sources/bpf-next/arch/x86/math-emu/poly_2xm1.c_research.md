# Research: sources/bpf-next/arch/x86/math-emu/poly_2xm1.c

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/math-emu/poly_2xm1.c`
- Purpose: Polynomial approximation for `2^x - 1` on a restricted input range, with quadrant-like shift handling and negative-argument identity.
- Important symbols: `poly_2xm1()`, coefficient arrays `lterms`, `hiterm`, `shiftterm*`.
- Dependencies/integration: Uses `Xsig` math helpers, `FPU_shrx`, `polynomial_Xsig`, `mul_Xsig_Xsig`, `div_Xsig`, rounding helpers, and constants from `reg_constant.h`.
- Risks/study notes: The routine assumes input is valid and `< 1`; `PARANOID` checks enforce that. The negative-argument path computes `-f(x)/(1+f(x))`, which is a key identity for understanding the control flow.
