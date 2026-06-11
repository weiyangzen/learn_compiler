# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/reconnect-signal.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/reconnect-signal.c`
Purpose: reconnect test where a specific middle thread receives a signal. Important symbols: `thread_2`, `unlocked`, `start2`, `start`, `handle`. Integration role: nested thread creation ensures the signaled thread is neither first nor last in a simple thread list. Risk: handshake is lightweight and depends on signal delivery timing.
