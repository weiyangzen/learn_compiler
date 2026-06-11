# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/infcall-failure.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/infcall-failure.c`
Creates two failure modes for inferior function calls used in breakpoint conditions: `func_segfault()` reads through null, and `func_bp()` contains a second breakpoint site. `foo()` and `main()` provide the first breakpoint path; integration role is testing GDB recovery/reporting when inferior calls fail or hit nested breakpoints.
