# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-hw-attach.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-hw-attach.c`
Attach-time hardware-watchpoint target with two `volatile` globals: `should_continue` gates forward progress, `watched_variable` is later written to trigger the watchpoint. `main` waits up to ~100 seconds for the debugger, then writes and prints the watched value. Dependencies are PID/process APIs and stdout; risk is attach timing and external synchronization.
