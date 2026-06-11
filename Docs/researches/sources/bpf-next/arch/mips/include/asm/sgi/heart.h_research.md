# Research: sources/bpf-next/arch/mips/include/asm/sgi/heart.h

Source group: `group-000782-28e18359cf15`
Grouped report: `Docs/researches/groups/group-000782-28e18359cf15_research.md`

## `sources/bpf-next/arch/mips/include/asm/sgi/heart.h`
- Purpose: MMIO register map and bit definitions for the SGI IP30 HEART system controller.
- Key symbols: `struct ip30_heart_regs`, timer constants `HEART_NS_PER_CYCLE`, many `HM_*`, `HC_*`, interrupt numbering/masks, `heart_regs`, and raw `heart_read/heart_write` aliases.
- Dependencies/integration/risk: depends on 64-bit MMIO access and IP30-specific platform code; HEART covers memory control, interrupt routing, errors, and timer state. Risk is high because the struct is hardware-layout sensitive and several fields are explicitly “purpose unknown,” so use must follow existing driver knowledge rather than guesswork.
