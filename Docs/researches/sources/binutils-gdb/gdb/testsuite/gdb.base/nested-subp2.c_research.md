# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/nested-subp2.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/nested-subp2.c`
Another GNU nested-function case: `length_str` defines nested callback `increment(char)` that updates captured local `count`, then passes it to `iter_str`. Integration role is reading non-local variables when the parent frame is not the immediate caller; dependency is nested-function trampolines/static links.
