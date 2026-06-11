# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/detach-step-over.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/detach-step-over.c`
Purpose: regression fixture for detaching while another thread is in displaced-step fixup territory. Important symbols: `n_threads`, `mypid`, `thread_func` with repeated increments, `again`, `SECONDS`, `signal(SIGUSR1, SIG_IGN)`. Integration role: many hot threads continuously hit a breakpoint-friendly instruction sequence while the harness reattaches. Risk: timing-sensitive and intentionally infinite.
