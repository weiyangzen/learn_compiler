# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/lineinc.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/lineinc.c`
Macro/include-order regression fixture using `#line` to force `lineinc1.h`, `lineinc2.h`, and `lineinc3.h` onto colliding/adjacent logical line numbers. Integration role is header inclusion ordering in macro tables and line bookkeeping; study note: the comments explain the targeted list-order bug.
