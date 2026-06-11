# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/step-over-process-exit.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/step-over-process-exit.c`
Purpose: process-exit during step-over, with either main or worker being the exiting thread depending on `other_thread_exits`. Important symbols: global `other_thread_exits`, worker `exit(0)` site, main `exit(0)` site, `alarm(30)`. Integration role: GDB toggles the flag to choose which exit path to study. Risk: intentionally abrupt termination.
