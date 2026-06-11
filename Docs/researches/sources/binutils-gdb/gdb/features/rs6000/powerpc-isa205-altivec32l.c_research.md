# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-altivec32l.c

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-altivec32l.c`
Generated 32-bit Linux ISA 2.05 + AltiVec description; it emits core, 64-bit-`fpscr` FPU, Linux regs, then AltiVec types/registers into `tdesc_powerpc_isa205_altivec32l`. Important symbols are unchanged AltiVec `vec128` helpers and vector regnums starting at 73 due to Linux. Integration role is modernized 32-bit vector layout; risk is mixing it up with older `powerpc-altivec32l.c`, where the FPU block differs.
