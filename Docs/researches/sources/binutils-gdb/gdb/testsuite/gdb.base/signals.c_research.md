# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/signals.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/signals.c`
Purpose: stepping-through-signal-trampoline fixture. It installs handlers for `SIGALRM`/`SIGUSR1` when present, increments global `count` around `alarm()` calls and helper calls `func1`/`func2`, and returns the count. Study note: repeated alarms create asynchronous interrupts interleaved with normal stepping.
