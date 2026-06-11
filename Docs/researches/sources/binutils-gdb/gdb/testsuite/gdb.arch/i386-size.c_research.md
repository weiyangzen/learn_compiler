# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-size.c

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-size.c`
Purpose: simpler symbol-size testcase where control jumps from `main` into a local-label body outside `main`’s declared size. `trap` is the observable stop point; `.size main, .-main` is the critical directive. Integration role is function-name attribution during PC lookup.
