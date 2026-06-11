# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-avx.c

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-avx.c`
AVX register-state test for YMM registers. It defines aligned `v8sf_t` data, duplicates it with `precise_aligned_dup`, loads chunks into `%ymm0`..`%ymm7` and on x86-64 `%ymm8`..`%ymm15`, stops at a breakpoint, then writes registers back to memory and prints `"Bye!"`. Dependencies are `"nat/x86-cpuid.h"` and included allocator helper `"precise-aligned-alloc.c"`. Integration role is validating GDB read/write of AVX register state and memory round-tripping. Risk is alignment and CPU-feature dependence; comments explain why 32-byte alignment is mandatory.
