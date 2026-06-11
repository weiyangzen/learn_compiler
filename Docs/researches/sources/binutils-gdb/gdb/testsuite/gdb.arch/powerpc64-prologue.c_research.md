# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/powerpc64-prologue.c

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/powerpc64-prologue.c`
Purpose: ppc64 variant of the PowerPC prologue-skipping corpus. `gdb2029` and `optimized_1` are 64-bit inline-assembly functions using `std/stdu/ld` and PPC64 frame conventions, with marker calls inside. Integration role is the same as the 32-bit file but for the 64-bit ABI, including LR save/restore and stack frame sizing differences.
