# Research: sources/binutils-gdb/gdb/sparc64-obsd-tdep.c

Source group: `group-000356-3d01dedf4c28`
Grouped report: `Docs/researches/groups/group-000356-3d01dedf4c28_research.md`

## `sources/binutils-gdb/gdb/sparc64-obsd-tdep.c`
OpenBSD/sparc64 ABI overlay: supports mixed old/new core-file layouts, sigtramp detection at randomized pages, kernel trapframe unwinding, user-thread register extraction, and OSABI initialization. Important symbols are `sparc64obsd_gregmap` vs `sparc64obsd_core_gregmap`, `sparc64obsd_frame_unwind`, `sparc64obsd_trapframe_unwind`, and the `bsd_uthread` supply/collect hooks; it depends on shared SPARC64/NetBSD helpers plus OpenBSD and SVR4 solib code. Risks/study notes: many offsets and signatures are release-sensitive, especially sigreturn offsets and uthread field locations, so this file is a concentration point for OS-version fragility.
