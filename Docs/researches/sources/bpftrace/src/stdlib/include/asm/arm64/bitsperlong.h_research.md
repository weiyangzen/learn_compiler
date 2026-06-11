# Research: sources/bpftrace/src/stdlib/include/asm/arm64/bitsperlong.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm/arm64/bitsperlong.h`
Purpose: hardcodes AArch64 long width to 64 and then includes the generic helper. Important symbols: `__BITS_PER_LONG 64`. Dependencies: `asm-generic/bitsperlong.h`. Integration: guarantees 64-bit width assumptions for arm64-targeted embedded compilation. Risks/study notes: simple but layout-critical.
