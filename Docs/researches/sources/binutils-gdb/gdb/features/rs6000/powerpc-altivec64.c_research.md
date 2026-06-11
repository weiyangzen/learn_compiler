# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-altivec64.c

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-altivec64.c`
Generated common64 + AltiVec description; it sets `powerpc:common64`, emits 64-bit core, FPU, and AltiVec helper types/registers into `tdesc_powerpc_altivec64`. Key symbols are 64-bit integer state, 128-bit `vr*`, and no Linux extras. Integration role is PPC64 user-level vector layout; main risk is width mismatch between 64-bit scalar state and 32-bit vector control regs like `vscr`/`vrsave`.
