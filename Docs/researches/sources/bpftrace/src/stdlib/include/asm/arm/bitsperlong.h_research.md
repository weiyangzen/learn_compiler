# Research: sources/bpftrace/src/stdlib/include/asm/arm/bitsperlong.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm/arm/bitsperlong.h`
Purpose: ARM-specific `bitsperlong` header in the embedded tree, effectively carrying the same compiler-macro fallback logic as the generic version. Important symbols: `__BITS_PER_LONG`, `__BITS_PER_LONG_LONG`. Dependencies: preprocessor builtins only. Integration: ensures `<asm/bitsperlong.h>` resolves on ARM targets without relying on host headers. Risks/study notes: width selection is ABI-critical even though the content is generic-looking.
