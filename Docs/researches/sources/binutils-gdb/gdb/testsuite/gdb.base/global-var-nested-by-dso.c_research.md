# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/global-var-nested-by-dso.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/global-var-nested-by-dso.c`
Main program calling `c_main()` then `b_main()`. Integration role is to load both DSOs and expose duplicated global names across nested/shared-library contexts; runtime behavior is otherwise trivial.
