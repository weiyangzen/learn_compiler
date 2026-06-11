# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/e500-prologue.c

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/e500-prologue.c`
e500 prologue-skip test using inline assembly to define `arg_passing_test2`. The assembly prologue includes `stwu`, save of `r31`, `mr 31,1`, then non-obvious instructions `mr 0,3` and `stb 0,8(31)` before epilogue; comments state the challenge is getting past those when analyzing the prologue. Integration role is to verify GDB can skip through argument-save/setup noise in PowerPC EABI/SPE-style frames. Study note: the inline asm function is the whole test.
