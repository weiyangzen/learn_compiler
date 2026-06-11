# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/pending-step.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/pending-step.c`
Purpose: scheduling-lock/pending-step fixture with one spawned thread plus main executing same loop body. Important symbols: `NUM`, global `args`, `thread_function` increment breakpoint. Integration role: both main and worker share the exact source site used for step control. Risk: no error checking and no natural termination except exit from main.
