# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-bad-printers.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-bad-printers.c`
Container-structure target for bad pretty-printer tests. It uses global `array[100]` to avoid malloc, provides `make_container` and `add_item`, and `main` creates one-item container `c` before the breakpoint. No dependencies. Integration role is providing a simple aggregate with iterable children.
