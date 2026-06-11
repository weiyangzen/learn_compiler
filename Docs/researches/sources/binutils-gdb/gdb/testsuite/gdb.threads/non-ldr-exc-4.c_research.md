# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/non-ldr-exc-4.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/non-ldr-exc-4.c`
Purpose: exec-by-worker variant without leader exit but with multiple extra threads. Important symbols mirror variant 3 minus `main_thread`. Integration role: isolates “non-leader exec with peer threads alive” from “leader already exited”. Risk is similar: synchronization and exec timing dominate.
