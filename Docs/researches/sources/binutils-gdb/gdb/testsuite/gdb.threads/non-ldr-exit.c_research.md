# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/non-ldr-exit.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/non-ldr-exit.c`
Purpose: non-leader thread calls `exit(0)` directly. Important symbols: worker `start` with `exit(0)` at `break-here`, main joins then aborts if control returns. Integration role: debugger can verify whole-process termination sourced from a worker thread. Risk is intentional abrupt exit.
