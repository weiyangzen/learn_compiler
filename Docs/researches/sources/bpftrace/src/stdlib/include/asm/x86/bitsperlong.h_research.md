# Research: sources/bpftrace/src/stdlib/include/asm/x86/bitsperlong.h

Source group: `group-004695-09672524c311`
Grouped report: `Docs/researches/groups/group-004695-09672524c311_research.md`

## `sources/bpftrace/src/stdlib/include/asm/x86/bitsperlong.h`
Purpose: choose x86 word size from target ABI. Important symbols: `__BITS_PER_LONG` is 64 only for `__x86_64__` without `__ILP32__`, else 32; includes `asm-generic/bitsperlong.h`. Integration role: downstream config for type widths and conditional constants. Risks/study notes: explicitly distinguishes x32 (`__ILP32__`) from LP64 x86_64, which is ABI-important.
