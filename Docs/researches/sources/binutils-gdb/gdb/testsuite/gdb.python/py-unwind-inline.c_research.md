# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-unwind-inline.c

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-unwind-inline.c`
Inline-call target for unwinder tests. `foo()` is always_inline and calls `bar()`, with `global_var` and `ans` providing enough execution to materialize inline frames for Python unwinder sniffing.
