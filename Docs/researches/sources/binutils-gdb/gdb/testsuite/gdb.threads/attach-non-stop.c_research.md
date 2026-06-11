# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/attach-non-stop.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/attach-non-stop.c`
Purpose: attach in non-stop mode to a thread-rich process. Important symbols: `n_threads`, `thread_func`, `alarm(30)`. Integration role: spawns 10 forever-sleeping threads and then loops forever in main, giving GDB stable attach targets. Risk is low beyond timing.
