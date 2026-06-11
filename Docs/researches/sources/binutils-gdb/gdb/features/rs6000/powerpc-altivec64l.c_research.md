# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-altivec64l.c

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-altivec64l.c`
Generated common64 Linux + AltiVec description; after core/FPU it inserts Linux `orig_r3`/`trap`, then defines AltiVec vector types and registers, storing the result in `tdesc_powerpc_altivec64l`. Important detail is the numbering offset: `vr0` starts at 73 rather than 71. Integration role is Linux/PPC64 vector debugging; risk is assuming equivalence with the non-Linux reg map.
