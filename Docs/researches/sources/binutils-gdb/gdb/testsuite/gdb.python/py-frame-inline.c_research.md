# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-frame-inline.c

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-frame-inline.c`
Inline-frame stepping fixture. `f` is always_inline and contains the breakpoint, while `g` is `noinline`; comments explain the deliberate stub line to avoid racey step-into expectations. This is about frame visibility and PC mapping for inlined functions.
