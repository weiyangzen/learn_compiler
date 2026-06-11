# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-tagged-pointer.c

Source group: `group-000368-90098d1c79c1`
Grouped report: `Docs/researches/groups/group-000368-90098d1c79c1_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-tagged-pointer.c`
Purpose: exercise tagged pointers on AArch64 by creating distinct high-bit tags for data and function pointers that still reference the same underlying address. Important symbols: `sp1/sp2`, `p1/p2`, and tagged `func_ptr`; the key stop is `sp2->i = 4321; /* breakpoint here.  */`. Dependencies: only `stdint.h`; the behavior under test is architectural/top-byte-ignore style pointer interpretation rather than library logic. Integration role: lets GDB compare, dereference, and print tagged versus untagged pointers. Risks/study notes: OR-ing `0xf000...` into a function pointer is nonportable in general C, but that is the exact edge case being tested.
