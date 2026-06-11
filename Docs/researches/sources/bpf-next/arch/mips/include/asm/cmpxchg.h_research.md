# Research: sources/bpf-next/arch/mips/include/asm/cmpxchg.h

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/include/asm/cmpxchg.h`
Purpose: architecture `xchg`/`cmpxchg` implementation using LL/SC, with fallbacks and 64-bit emulation support on 32-bit SMP. Key symbols: `arch_xchg`, `arch_cmpxchg`, `arch_cmpxchg64`, `__xchg_asm`, `__cmpxchg_asm`, bad-pointer/error stubs. Dependencies/integration: depends on LL/SC barriers, CPU feature checks, and raw local IRQ save/restore for fallback/emulation paths. Risks/study: the 32-bit SMP `cmpxchg64` path temporarily disables interrupts to keep paired 32-bit halves coherent across the inline assembly sequence.
