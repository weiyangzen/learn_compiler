# Research: sources/bpftrace/src/stdlib/include/asm/mips/rwonce.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm/mips/rwonce.h`
Purpose: MIPS-local copy of the generic READ/WRITE-once helper header. Important symbols: `READ_ONCE`, `WRITE_ONCE`, nocheck helpers, and compile-time size assertions. Dependencies: Linux compiler/KASAN/KCSAN headers. Integration: provides `<asm/rwonce.h>` under MIPS in the embedded include set. Risks/study notes: semantics remain compiler-barrier oriented; synchronization correctness is still the caller’s job.
