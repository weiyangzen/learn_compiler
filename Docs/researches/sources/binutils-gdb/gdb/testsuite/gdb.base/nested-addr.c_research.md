# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/nested-addr.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/nested-addr.c`
Allocates an array of `foo { int a; int b; }`, assigns nested elements, and stops at `BREAK`. Integration role is evaluating nested address/member expressions over heap arrays; dependency is `calloc`.
