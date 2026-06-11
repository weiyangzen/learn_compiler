# Research: sources/bpf-next/arch/sh/include/asm/cmpxchg-irq.h

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/include/asm/cmpxchg-irq.h`
Purpose: fallback `xchg`/`cmpxchg` implementation by disabling local IRQs. Key symbols: `xchg_u32/u16/u8`, `__cmpxchg_u32()`. Integration role: used on non-LLSC/non-GUSA/non-CAS systems. Study note: barrier semantics come from interrupt save/restore path.
