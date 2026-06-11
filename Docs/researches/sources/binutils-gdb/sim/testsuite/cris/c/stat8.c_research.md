# Research: sources/binutils-gdb/sim/testsuite/cris/c/stat8.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/stat8.c`
Direct `syscall(SYS_lstat64, ".", NULL)` bad-buffer test, again accepting `EINVAL` or `EFAULT`; it bypasses glibc, which would segfault first. Role is raw syscall ABI validation.
