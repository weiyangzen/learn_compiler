# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-dlmopen-lib.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-dlmopen-lib.c`
Shared library exporting visible `inc(int)`, which reads external `gdb_dlmopen_glob` and returns `n + amount`. It integrates with the dependency DSO and `mi-dlmopen.c` to test symbol resolution across loader namespaces; the breakpoint comment `bp.inc` marks the interesting call site.
