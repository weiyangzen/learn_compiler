# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/non-ldr-exc-2.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/non-ldr-exc-2.c`
Purpose: variant where the worker first joins the main thread before execing. Important symbols: `main_thread`, `thread_execler`, `pthread_exit` in main. Integration role: leader is gone before the exec attempt, stressing non-leader exec handling. Risk: join/exec ordering is intentionally narrow.
