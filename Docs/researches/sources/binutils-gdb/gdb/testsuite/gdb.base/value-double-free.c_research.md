# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/value-double-free.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/value-double-free.c`
Despite the name, this file is about watchpoint/value timing: `volatile int var` is written twice so the second store can be reliably observed even if the first exact instruction stop is missed. `empty()` is just extra symbol surface. Integration role is debugger watchpoint behavior; the main study note is the explicit PR-38 workaround comment.
