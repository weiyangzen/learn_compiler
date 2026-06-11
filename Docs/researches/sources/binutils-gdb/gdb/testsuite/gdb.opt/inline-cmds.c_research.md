# Research: sources/binutils-gdb/gdb/testsuite/gdb.opt/inline-cmds.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/inline-cmds.c`
Inline command/breakpoint behavior testcase. Inline functions `func1`, `func2`, `func3`, `outer_inline1`, `outer_inline2` are mixed with external helpers `bar`, `marker`, `noinline`, and `main` has several explicitly marked breakpoint lines. No local definitions for the helpers means this TU integrates with companion code. Study focus is how MI/CLI commands map breakpoints and stepping around inline call sites.
