# Research: sources/bpf-next/arch/arm/include/asm/cmpxchg.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/cmpxchg.h`
Purpose: ARM `xchg`/`cmpxchg` backend. Key symbols are `__arch_xchg`, `arch_xchg_relaxed`, `arch_cmpxchg*_relaxed/local`, and 64-bit `__cmpxchg64`; implementation switches between `ldrex/strex`, `swp/swpb`, emulation helpers, or IRQ-masked fallbacks depending on CPU generation and errata (`swp_is_buggy`). Depends on barriers, prefetch, irqflags, and `linux/cmpxchg-emu.h`; it underlies generic lock-free primitives. Risks/study: ARMv6 only partially supports byte/halfword cmpxchg, pre-v6 forbids SMP, and memory ordering here is mostly relaxed.
