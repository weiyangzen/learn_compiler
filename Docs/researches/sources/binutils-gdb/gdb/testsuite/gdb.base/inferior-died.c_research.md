# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/inferior-died.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/inferior-died.c`
Forks; child calls `function()` which exits immediately at a marked line, parent waits. Integration role is handling of inferiors that die in a forked context; risk is expected early child termination.
