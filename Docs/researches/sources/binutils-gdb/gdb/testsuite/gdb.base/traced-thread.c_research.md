# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/traced-thread.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/traced-thread.c`
Purpose: reproduce failure when one non-main thread of a process is already ptrace-traced by another process. Parent/child communicate a thread TID over `pipe`, child creates a background thread `block()` that records `bg_tid` and sleeps, parent `PTRACE_SEIZE`s that TID then also sleeps. Risk/study note: Linux-specific `ptrace`/`gettid` semantics are fundamental; the goal is to deny GDB clean attach to the whole process.
