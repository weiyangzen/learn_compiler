# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/corethreads.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/corethreads.c`
Purpose: produces a core from a secondary thread after asserting thread identity. Important symbols: globals `thread0`, `thread1`, worker `start` asserting `pthread_self()==thread1` then `abort()`. Integration role: GDB can inspect thread identities in a core. Risk: relies on `abort` as the intentional terminator.
