# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-altivec32.c

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-altivec32.c`
Generated common 32-bit user-level PowerPC plus AltiVec description; it sets architecture `powerpc:common`, emits core and FPU, then defines the AltiVec vector types/union and `vr*` registers into `tdesc_powerpc_altivec32`. Important details are vector registers starting at regnum 71 and no Linux/OEA state. Integration role is a compact UISA+vector layout; risk is confusing it with 7400-style descriptions, since this one has no OEA/system SPR block.
