# Research: sources/bpf-next/arch/sh/include/asm/cmpxchg-xchg.h

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/include/asm/cmpxchg-xchg.h`
Purpose: generic 8/16-bit `xchg` emulation layered on a 32-bit `__cmpxchg_u32()`. Key symbols: `__xchg_cmpxchg()`, `xchg_u16()`, `xchg_u8()`. Risks/study notes: computes byte/bit offsets with endian handling and loops until a 32-bit cmpxchg succeeds.
