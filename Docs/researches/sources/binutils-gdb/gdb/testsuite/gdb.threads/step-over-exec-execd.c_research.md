# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/step-over-exec-execd.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/step-over-exec-execd.c`
Purpose: replacement image for step-over-across-exec tests. Important symbols: global `a_variable_in_execd`, local `foo`, `main` returning the global. Integration role: lets GDB confirm symbol/state after exec lands in the new image. Risk is negligible.
