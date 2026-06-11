# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/list-dot-nodebug.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/list-dot-nodebug.c`
Defines `bar(int *p)`, `main`, and custom `_start` that calls `main` then loops forever. Integration role is list/current-location behavior in nodebug-like setups and custom entry flow; study note: `*p++` increments the pointer, not the pointee.
