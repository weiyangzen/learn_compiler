# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/non-ldr-exc-3.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/non-ldr-exc-3.c`
Purpose: variant with extra looping threads present when a non-leader exec occurs after leader exit. Important symbols: `THREADS`, `barrier`, `thread_execler`, `just_loop`, `loop_thread[]`. Integration role: adds concurrent noise while preserving a synchronized launch before exec. Risk: heavily timing-dependent and intentionally leaves background loops active until exec.
