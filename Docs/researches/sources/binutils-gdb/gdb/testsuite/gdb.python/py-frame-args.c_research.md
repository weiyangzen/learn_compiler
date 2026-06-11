# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-frame-args.c

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-frame-args.c`
Frame-argument display fixture. It builds nested structs `s`/`ss`, initializes them, and calls `foo(42, ss)` with a breakpoint in `foo`, giving GDB a concrete composite-by-value argument list to render.
