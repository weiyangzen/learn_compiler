# Research: sources/binutils-gdb/gdb/testsuite/gdb.server/stop-reply-no-thread-multi.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.server/stop-reply-no-thread-multi.c`
Purpose: multithreaded stop-reply fixture where thread IDs matter. Important symbols: `worker_blocked`, `main_blocked`, `unlock_worker`, `unlock_main`, `breakpt`, worker thread, `alarm(99)`; dependencies `pthread`, `unistd`, `stdlib`. Integration role: deterministic handshake so a worker hits `breakpt` only after the main thread has observed startup. Risk: spin loops rely on volatile polling and scheduler fairness.
