# Research: sources/bpftrace/src/stdlib/include/asm/loongarch/bitsperlong.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm/loongarch/bitsperlong.h`
Purpose: LoongArch-local `bitsperlong` header with the same fallback logic as the generic version. Important symbols: `__BITS_PER_LONG`, `__BITS_PER_LONG_LONG`. Dependencies: compiler builtins only. Integration: serves `<asm/bitsperlong.h>` for LoongArch in the embedded include tree. Risks/study notes: width mismatches would ripple across all included ABI types.
