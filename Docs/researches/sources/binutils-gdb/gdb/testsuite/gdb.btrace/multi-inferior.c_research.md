# Research: sources/binutils-gdb/gdb/testsuite/gdb.btrace/multi-inferior.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/multi-inferior.c`
Null inferior for multi-inferior branch-trace tests. It returns immediately, so the harness can create/manipulate multiple inferiors without program-side noise. No risks beyond needing a distinct executable image.
