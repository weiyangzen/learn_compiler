# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/non-stop-fair-events.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/non-stop-fair-events.c`
Purpose: non-stop event fairness stress. Important symbols: `NUM_THREADS`, `signal_thread`, `got_sig`, `handler`, `INF_LOOP`, worker and main loops with `loop_broke`, timeout derived from `TIMEOUT`. Integration role: one thread repeatedly receives `SIGUSR1` while many others spin, exercising fair event delivery. Risks: global `signal_thread` must be set by the harness, and execution is highly timing-based.
