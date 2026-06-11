# Research: sources/binutils-gdb/gdb/testsuite/gdb.multi/watchpoint-multi-exit.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/watchpoint-multi-exit.c`
Fork/wait target for watchpoint behavior around child exit. Globals `globalvar` and `expect_signaled` are debugger-controlled, `marker` and `child_function` are stable symbols, and parent validates child termination mode with `waitpid` macros before hitting `marker()`. Depends on fork/wait syscalls. Risk/study: exit-vs-signal expectations are externally injected, so correctness depends on harness setup.
