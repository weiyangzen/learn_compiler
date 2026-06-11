# Research: sources/bpf-next/tools/include/asm-generic/bitops/__ffs.h

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/include/asm-generic/bitops/__ffs.h`
- Implements `__ffs(unsigned long)` for tools code: find the first set bit in a nonzero word. It conditionally handles 64-bit `long` and then narrows with fixed masks.
- Integration role: consumed by higher-level bitops helpers through `asm-generic/bitops.h`.
- Risk/study note: behavior is undefined for zero input, matching kernel conventions.
