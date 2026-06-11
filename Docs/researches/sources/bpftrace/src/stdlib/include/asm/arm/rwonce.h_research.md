# Research: sources/bpftrace/src/stdlib/include/asm/arm/rwonce.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm/arm/rwonce.h`
Purpose: provides READ/WRITE-once compiler-barrier-style access macros and nocheck helpers for ARM via a generic implementation. Important symbols: `READ_ONCE`, `WRITE_ONCE`, `READ_ONCE_NOCHECK`, `compiletime_assert_rwonce_type`, `read_word_at_a_time`. Dependencies: Linux compiler/KASAN/KCSAN headers. Integration: available to embedded sources that need kernel-style single-access semantics. Risks/study notes: this is about compiler behavior, not full memory ordering; misuse can look correct while still being race-prone.
