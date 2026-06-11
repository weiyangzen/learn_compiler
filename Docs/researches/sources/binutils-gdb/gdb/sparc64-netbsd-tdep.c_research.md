# Research: sources/binutils-gdb/gdb/sparc64-netbsd-tdep.c

Source group: `group-000356-3d01dedf4c28`
Grouped report: `Docs/researches/groups/group-000356-3d01dedf4c28_research.md`

## `sources/binutils-gdb/gdb/sparc64-netbsd-tdep.c`
NetBSD/sparc64 ABI support: regset map, sigcontext-based signal unwinding, and OS ABI registration. Important symbols are `sparc64nbsd_gregmap`, `sparc64nbsd_sigcontext_saved_regs`, the sigcontext unwinder, and `sparc64nbsd_init_abi`; dependencies include shared SPARC64 frame code, generic NetBSD setup, and SVR4 solib handling. Risks/study notes: FP register recovery is explicitly unfinished (`TODO`), and signal unwinding again depends on fixed stack layouts plus StackGhost `%i7` decoding.
