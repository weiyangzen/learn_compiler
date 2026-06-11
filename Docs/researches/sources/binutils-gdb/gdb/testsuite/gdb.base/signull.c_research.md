# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/signull.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/signull.c`
Purpose: test null data/code accesses and recovery with `sigsetjmp`/`siglongjmp`. It defines four `enum tests` modes, volatile pointers `data`, `code`, `desc`, a handler `keeper()` that longjmps, and `bowler()` that attempts null reads/writes/function calls depending on `test`; `main` loops through repeated fault/recovery cycles. Risk/study note: descriptor-call mode specifically targets architectures with function descriptors.
