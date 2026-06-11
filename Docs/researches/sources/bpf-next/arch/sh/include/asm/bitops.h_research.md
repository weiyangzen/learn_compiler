# Research: sources/bpf-next/arch/sh/include/asm/bitops.h

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/include/asm/bitops.h`
Purpose: top-level SH bitops selector plus local `ffz`/`__ffs` implementations. Key symbols: backend includes chosen by CPU config, inline `ffz()` and `__ffs()`, generic helpers includes. Integration role: central bitops ABI for the architecture. Study note: backend choice mirrors atomic/cmpxchg strategy selection.
