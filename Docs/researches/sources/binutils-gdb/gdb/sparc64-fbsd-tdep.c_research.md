# Research: sources/binutils-gdb/gdb/sparc64-fbsd-tdep.c

Source group: `group-000356-3d01dedf4c28`
Grouped report: `Docs/researches/groups/group-000356-3d01dedf4c28_research.md`

## `sources/binutils-gdb/gdb/sparc64-fbsd-tdep.c`
FreeBSD/sparc64 ABI layer: defines regset mappings, sigtramp unwinding from `ucontext_t`/`mcontext_t`, and OSABI initialization. Important symbols are `sparc64fbsd_gregmap`, `sparc64fbsd_sigtramp_frame_cache`, `sparc64fbsd_gregset`/`fpregset`, and `sparc64fbsd_init_abi`; it depends on generic FreeBSD setup plus shared SPARC64 and SVR4 solib code. Study note: floating-point save restoration is conditional on `FPRS_FEF`, so missing FP state in signal frames is an expected case.
