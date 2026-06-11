# Research: sources/bpftrace/src/stdlib/include/asm/powerpc/rwonce.h

Source group: `group-004695-09672524c311`
Grouped report: `Docs/researches/groups/group-004695-09672524c311_research.md`

## `sources/bpftrace/src/stdlib/include/asm/powerpc/rwonce.h`
Purpose: powerpc-facing copy of Linux `READ_ONCE`/`WRITE_ONCE` primitives that suppress compiler refetch/merge/reorder around single accesses. Important symbols: `compiletime_assert_rwonce_type`, `__READ_ONCE`, `READ_ONCE`, `__WRITE_ONCE`, `WRITE_ONCE`, `READ_ONCE_NOCHECK`, `read_word_at_a_time`; includes `linux/compiler_types.h`, `linux/kasan-checks.h`, `linux/kcsan-checks.h`. Integration role: concurrency and low-level memory-access header for code that must preserve load/store shape while still cooperating with KASAN/KCSAN, except for the explicit `NOCHECK` helper. Risks/study notes: supports only native-word or `long long` sizes; comments explicitly admit possible tearing/non-atomicity on some 32-bit cases, and `read_word_at_a_time` intentionally bypasses `READ_ONCE` due to alignment/LTO constraints.
