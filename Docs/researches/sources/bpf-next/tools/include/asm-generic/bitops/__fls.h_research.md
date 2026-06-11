# Research: sources/bpf-next/tools/include/asm-generic/bitops/__fls.h

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/include/asm-generic/bitops/__fls.h`
- Implements `generic___fls()` and maps `__fls()` to it when the arch does not override it. It finds the most significant set bit in a nonzero `unsigned long`.
- Important configuration: branches on `BITS_PER_LONG` to handle 32- vs 64-bit word sizes. Depends on `<asm/types.h>`.
- Risk/study note: undefined for zero input, again matching kernel semantics.
