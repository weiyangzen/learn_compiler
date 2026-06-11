# Research: sources/bpftrace/src/stdlib/include/asm/arm64/rwonce.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm/arm64/rwonce.h`
Purpose: arm64-local copy of the generic READ/WRITE-once helpers. Important symbols: `READ_ONCE`, `WRITE_ONCE`, `READ_ONCE_NOCHECK`, `read_word_at_a_time`. Dependencies: Linux compiler/KASAN/KCSAN support headers. Integration: makes kernel-style access macros available under `<asm/rwonce.h>`. Risks/study notes: semantics are subtle and mostly about compiler instrumentation/optimization boundaries.
