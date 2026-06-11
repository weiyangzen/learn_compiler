# Research: sources/bpf-next/arch/sh/include/asm/tlbflush.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/tlbflush.h`
- Purpose/key symbols: SH TLB flush API surface, with local and SMP-broadcast variants for all/mm/range/page/kernel-range/one-entry flushes.
- Dependencies/integration/risks: Used throughout MM and context-switch code. Risk is that SMP vs UP semantics change via macros, so call sites rely on this header for the correct broadcast behavior.
