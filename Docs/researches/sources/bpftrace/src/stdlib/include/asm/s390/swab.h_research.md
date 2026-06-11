# Research: sources/bpftrace/src/stdlib/include/asm/s390/swab.h

Source group: `group-004695-09672524c311`
Grouped report: `Docs/researches/groups/group-004695-09672524c311_research.md`

## `sources/bpftrace/src/stdlib/include/asm/s390/swab.h`
Purpose: declare whether generic 64-bit byte swapping may route through 32-bit operations on s390. Important symbols: `__SWAB_64_THRU_32__` on 32-bit GNU non-strict or kernel builds, via `asm/bitsperlong.h`. Integration role: config-only header for generic swab implementations. Risks/study notes: no arch asm optimization exists here; this is capability plumbing only.
