# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-isa207-htm-vsx64l.c

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa207-htm-vsx64l.c`
Generated PPC64 Linux ISA 2.07 HTM/VSX-rich description; it mirrors the 32-bit HTM variant but uses common64 core widths and `power64-htm-core.xml` semantics, storing into `tdesc_powerpc_isa207_htm_vsx64l`. Key details are 64-bit checkpointed `cr0`-`cr31`/`clr`/`cctr`, 64-bit PMU and HTM SPRs, and the same checkpointed FPU/AltiVec/VSX/PPR/DSCR/TAR banks. Integration role is the maximal PPC64 Linux transactional-memory register map; main risk is that similarly named normal and checkpointed registers (`ppr` vs `cppr`, `tar` vs `ctar`, etc.) can be confused during maintenance.
