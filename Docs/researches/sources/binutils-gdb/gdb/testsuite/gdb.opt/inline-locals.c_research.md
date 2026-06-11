# Research: sources/binutils-gdb/gdb/testsuite/gdb.opt/inline-locals.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/inline-locals.c`
Inline locals/stack-locals testcase. `func1` allocates a 64-int local array and publishes its address via global `array_p`, `func2` wraps it, and inline `scoped` creates nested lexical scopes with marked breakpoint lines. Depends on compiler inlining and external `bar()`. Risks/study: exposing an address to a local array is deliberate for debugger inspection but invalid outside the active frame.
