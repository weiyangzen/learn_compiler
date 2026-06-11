# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/macro-source-path.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/macro-source-path.c`
References macro `ONE` without defining it locally and defines `TWO 2`. Integration role is source-path-sensitive macro lookup where `ONE` must come from external compilation context; risk is intentional compile-time dependence on harness-provided macros.
