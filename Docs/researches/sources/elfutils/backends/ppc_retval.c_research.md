# Research: sources/elfutils/backends/ppc_retval.c

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/ppc_retval.c`
Purpose: models Linux/PPC return-value ABI. Important symbols: integer `r3-r6`, `f1`, vector `vr2`, aggregate hidden pointer in `r3`, `SVR4_STRUCT_RETURN` disabled, and placeholder `ppc_altivec_abi()` always returning true. Integration role: classifies small scalars, Altivec vectors, and aggregates for return-location reporting; risk is that vector handling depends on a stubbed ABI check and struct-return policy is hardcoded rather than attribute-driven.
