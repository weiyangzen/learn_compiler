# Research: sources/binutils-gdb/gdb/testsuite/gdb.btrace/unknown_functions.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/unknown_functions.c`
Small call-chain target where `test()` calls forward-declared static `foo()`, which calls static `bar()`. Repeating `test()` twice in `main` creates repeated call history and lets GDB reason about static/non-exported functions that may appear “unknown” in some trace backends. Risk is low.
