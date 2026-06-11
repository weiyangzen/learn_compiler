# Research: sources/binutils-gdb/gold/testsuite/gc_dynamic_list_test.c

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/gc_dynamic_list_test.c`
Defines `keep()` and a trivial `main()`, with the explicit goal that `keep` survive garbage collection because it is named in a `--dynamic-list` script. It is a minimal reachability test: no ordinary code references keep the symbol alive.
