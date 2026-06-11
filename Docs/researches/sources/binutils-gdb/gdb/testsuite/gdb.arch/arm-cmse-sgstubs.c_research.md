# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/arm-cmse-sgstubs.c

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/arm-cmse-sgstubs.c`
Tests ARM CMSE secure gateway stubs by manually placing `func` into `.gnu.sgstubs` via inline asm. Important symbols are `__acle_se_func`, `func`, `fun1`, and `main`; `func` consists of `nop @sg` and a branch to `__acle_se_func`. Dependency is ARM assembler section control and `printf`. Integration role is to give GDB a real SG stub section/function to inspect/step through. Risk is target/toolchain dependence on CMSE-aware syntax and section semantics.
