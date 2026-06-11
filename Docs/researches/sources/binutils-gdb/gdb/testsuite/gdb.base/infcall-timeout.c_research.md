# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/infcall-timeout.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/infcall-timeout.c`
Defines `function_that_never_returns()` as an infinite `sleep(1)` loop and sets an alarm in `main`. Integration role is timeout/cancellation behavior for inferior calls from GDB; risk is intentional hang without harness intervention.
