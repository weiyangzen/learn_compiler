# Research: sources/bpftrace/src/stdlib/include/asm/x86/types.h

Source group: `group-004695-09672524c311`
Grouped report: `Docs/researches/groups/group-004695-09672524c311_research.md`

## `sources/bpftrace/src/stdlib/include/asm/x86/types.h`
Purpose: minimal x86 UAPI type header. Important symbols: includes `asm-generic/int-ll64.h` only. Integration role: adopts the generic `int-ll64` model as the base integer typedef surface. Risks/study notes: x86 specialization happens elsewhere (`bitsperlong`, `posix_types`), not here.
