# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/list-dot-nodebug-extra.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/list-dot-nodebug-extra.c`
Defines `foo(int *x)` calling external `bar(x)`. Integration role is extra nodebug object code so `list .` behavior can be exercised even when some code lacks full debug associations.
