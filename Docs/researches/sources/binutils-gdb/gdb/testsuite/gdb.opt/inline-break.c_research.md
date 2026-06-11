# Research: sources/binutils-gdb/gdb/testsuite/gdb.opt/inline-break.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/inline-break.c`
Comprehensive inline-breakpoint stress test. It defines many static/non-static inline combinations (`func1`..`func8`, `inline_func*`, `func_inline_callee/caller`, `func_extern_caller`) and `main` drives each scenario with a `volatile int x` to prevent call folding. Dependencies are compiler support for `gnu_inline`/`always_inline`. Study focus is breakpoint placement, inline frame skipping, repeated inlined-call locations, and name-based breakpoint resolution when multiple inline bodies map to one PC.
