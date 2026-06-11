# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/names.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/names.c`
Purpose: thread naming test. Important symbols: `thread_data { name, barrier }`, `pthread_setname_np` on main and workers, `all_threads_ready`. Integration role: all names are assigned before the first barrier release so GDB can inspect them reliably. Risk: GNU-specific naming API.
