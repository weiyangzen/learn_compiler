# Research: sources/binutils-gdb/gdb/testsuite/gdb.multi/multi-remote-target.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/multi-remote-target.c`
Fork-based remote/multi-target testcase. Both parent and child call stable breakpoint target `breakpt()`, parent then `waitpid`s and asserts normal child exit. Depends on `fork`, `waitpid`, `assert`, and libc exit. Study note: symmetric parent/child breakpoint hits are the key behavior.
