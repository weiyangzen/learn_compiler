# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/weaklib1.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/weaklib1.c`
Defines weak symbol `bar()` that prints `"bar in u1"`. It is meant to be linked with another object that defines a strong `bar`, so GDB can inspect weak/strong symbol resolution. Study note: the `__attribute__((weak))` is the core feature.
