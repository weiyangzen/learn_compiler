# Research: sources/binutils-gdb/gdb/sparc-obsd-tdep.c

Source group: `group-000356-3d01dedf4c28`
Grouped report: `Docs/researches/groups/group-000356-3d01dedf4c28_research.md`

## `sources/binutils-gdb/gdb/sparc-obsd-tdep.c`
OpenBSD/sparc extends the NetBSD ABI with different sigtramp detection and user-thread register extraction. It detects random-mapped sigtramps by matching instructions at page-relative offsets, reuses `sparc32nbsd_sigcontext_saved_regs` for unwinding, and installs `bsd_uthread` supply/collect hooks using fixed offsets for saved `%fp`/`%i7`. Integration role is an OSABI overlay on top of `sparc32nbsd_init_abi`; risks are the hard-coded trampoline instruction signatures and thread-structure offsets.
