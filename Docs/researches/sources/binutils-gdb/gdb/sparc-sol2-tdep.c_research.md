# Research: sources/binutils-gdb/gdb/sparc-sol2-tdep.c

Source group: `group-000356-3d01dedf4c28`
Grouped report: `Docs/researches/groups/group-000356-3d01dedf4c28_research.md`

## `sources/binutils-gdb/gdb/sparc-sol2-tdep.c`
Solaris 32-bit SPARC ABI support: core-regset mappings, signal-trampoline unwinding via `ucontext_t`, and Solaris gdbarch setup. Important symbols are `sparc32_sol2_gregmap`, `sparc32_sol2_fpregmap`, `sparc32_sol2_sigtramp_frame_cache`, and `sparc32_sol2_init_abi`; dependencies include `sol2-tdep`, SVR4 solib handling, and shared SPARC prologue/frame code. Study note: signal unwinding distinguishes flushed vs unflushed register windows using a saved flag at `mcontext_addr + 19 * 4`, leaving locals/ins unknown if windows were not flushed.
