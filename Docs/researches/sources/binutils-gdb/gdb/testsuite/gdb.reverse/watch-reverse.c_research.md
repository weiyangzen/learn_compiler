# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/watch-reverse.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/watch-reverse.c`
Comprehensive reverse-watchpoint workload combining globals, loops, pointer-to-struct indirection, local/static locals in `func2`, recursion, buffer writes, and optional `read` I/O. Marker functions partition phases, and comments explain subtle watchpoint hazards like value-chain reinsertion and same-line instruction placement; this is one of the denser semantic tests in the set.
