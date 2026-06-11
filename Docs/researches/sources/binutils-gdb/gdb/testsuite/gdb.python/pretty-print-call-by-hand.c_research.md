# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/pretty-print-call-by-hand.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/pretty-print-call-by-hand.c`
Target for a pretty-printer that itself calls back into the inferior. `struct mytype { char *x; }`, recursive `rec`, function `f()` with deep recursion, and recursive `g(mt, depth)` create layered call stacks; `main` initializes `mt.x` and calls `g`. No dependencies. Study focus is safety/reentrancy of pretty-printer-triggered inferior calls and frame selection.
