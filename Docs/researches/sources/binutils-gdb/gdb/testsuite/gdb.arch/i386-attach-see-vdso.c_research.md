# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-attach-see-vdso.c

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-attach-see-vdso.c`
Simple attach target that just calls `pause()` and returns 1. Purpose is to keep a live i386 process around long enough for GDB to attach and inspect mappings such as vDSO/vsyscall. Dependency is `unistd.h`. Study note: no code behavior beyond blocking is relevant.
