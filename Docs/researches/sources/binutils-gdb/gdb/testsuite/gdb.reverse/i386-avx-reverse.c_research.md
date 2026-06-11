# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/i386-avx-reverse.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/i386-avx-reverse.c`
Large AVX/VEX reverse-record corpus covering moves, shuffles, broadcasts, arithmetic, comparisons, packs, converts, extracts/inserts, and mixed memory/register forms across many helper functions. Important configuration is inclusion of `precise-aligned-alloc.c` for aligned dynamic buffers and the extensive comment markers naming test regions; risk is very high architecture/assembler/CPU-feature dependence and subtle inline-asm clobber expectations.
