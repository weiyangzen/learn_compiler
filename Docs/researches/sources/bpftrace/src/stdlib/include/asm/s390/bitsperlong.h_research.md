# Research: sources/bpftrace/src/stdlib/include/asm/s390/bitsperlong.h

Source group: `group-004695-09672524c311`
Grouped report: `Docs/researches/groups/group-004695-09672524c311_research.md`

## `sources/bpftrace/src/stdlib/include/asm/s390/bitsperlong.h`
Purpose: choose 32- vs 64-bit long width for s390 vs s390x. Important symbols: `__BITS_PER_LONG` set by `__s390x__`, then includes `asm-generic/bitsperlong.h`. Integration role: base configuration input for type and swab headers. Risks/study notes: compile target macro correctness is essential because many struct and constant choices downstream depend on this.
