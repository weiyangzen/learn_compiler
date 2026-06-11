# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/write_mem.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/write_mem.c`
Infinite `while (1);` loop with a dead `return 0;` afterward. This is a pure live-process target for memory-write tests where the harness needs an attached/running inferior but not meaningful program behavior. Risk is intentional nontermination.
