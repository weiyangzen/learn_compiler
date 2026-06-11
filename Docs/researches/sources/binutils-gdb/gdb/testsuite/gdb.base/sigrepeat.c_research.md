# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/sigrepeat.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/sigrepeat.c`
Purpose: flood GDB with rapidly repeating timer signals. Two handlers track `done[]`/`repeats[]` for `SIGALRM` and `SIGVTALRM`, disable timers and ignore the signal after enough repeats, and busy-wait on `sigpending` to force back-to-back delivery; `main` installs both handlers and arms repeating timers. Risk/study note: this deliberately creates hostile async conditions and may expose scheduler/timer portability issues.
