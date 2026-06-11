# Research: sources/binutils-gdb/gdb/testsuite/gdb.multi/detach-stepi.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/detach-stepi.c`
Tiny stepping/detach testcase with two stack frames. `a_function` and `main` each create a local then return. No dependencies. Integration role is to make instruction-level stepping and detach state restoration easy to reason about.
