# Research: sources/binutils-gdb/gdb/testsuite/gdb.btrace/data.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/data.c`
Very small branch-trace data-flow test. `test()` increments static local `loc` and adds it into static global `glob`, with comments `test.1`..`main.4` serving as trace anchors. Integration role is instruction/function history around static data updates; risk is low.
