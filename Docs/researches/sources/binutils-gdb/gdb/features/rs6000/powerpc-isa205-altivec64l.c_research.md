# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-altivec64l.c

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-altivec64l.c`
Generated common64 Linux ISA 2.05 + AltiVec description; it sets `powerpc:common64`, emits core/FPU/Linux, then AltiVec types and `vr*` registers into `tdesc_powerpc_isa205_altivec64l`. Important details are 64-bit GPRs plus 64-bit `fpscr`, with AltiVec numbering starting at 73. Integration role is the PPC64 modern vector baseline before VSX; risk is mostly regnum drift across closely related variants.
