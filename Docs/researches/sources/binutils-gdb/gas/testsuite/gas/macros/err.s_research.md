# Research: sources/binutils-gdb/gas/testsuite/gas/macros/err.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/macros/err.s`
Simple recursive macro error case: macro `m` expands `m`, then invocation `m` causes self-recursion. Integration role is recursion detection/termination diagnostics in macro expansion. Study note: this is the minimal reproducer for runaway macro recursion.
