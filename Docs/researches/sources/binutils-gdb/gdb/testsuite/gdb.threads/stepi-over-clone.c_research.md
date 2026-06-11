# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/stepi-over-clone.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/stepi-over-clone.c`
Purpose: `stepi` over thread creation, optionally including a third thread and an extra idle thread via environment. Important symbols: `start_third_thread`, `thread_worker_1`, `thread_worker_2`, `thread_idle_loop`, `MAKE_EXTRA_THREAD`. Integration role: debugger can toggle `start_third_thread` before stepping to create extra announcement complexity. Risk: long sleeps and environment-dependent topology.
