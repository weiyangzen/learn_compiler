# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/process-exit-status-is-leader-exit-status.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/process-exit-status-is-leader-exit-status.c`
Purpose: verifies reported process exit status comes from the leader, not an arbitrary thread. Important symbols: `NUM_THREADS`, barrier, `do_exit` using raw `syscall(SYS_exit, exitcode)`, worker `start`. Integration role: all threads exit nearly simultaneously with distinct codes, leader using `1`. Risk: Linux syscall dependence and subtle group-exit semantics are the whole point.
