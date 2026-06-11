# Research: sources/bpftrace/src/stdlib/include/asm/loongarch/rwonce.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm/loongarch/rwonce.h`
Purpose: LoongArch-local copy of generic READ/WRITE-once helper macros. Important symbols: `READ_ONCE`, `WRITE_ONCE`, `READ_ONCE_NOCHECK`, instrumentation-aware helpers. Dependencies: Linux compiler/KASAN/KCSAN headers. Integration: kernel-style access semantics for LoongArch-targeted embedded code. Risks/study notes: same semantic caveats as other `rwonce` copies, plus sync burden.
