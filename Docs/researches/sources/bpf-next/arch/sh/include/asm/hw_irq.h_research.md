# Research: sources/bpf-next/arch/sh/include/asm/hw_irq.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/hw_irq.h`
- Purpose/key symbols: Low-level IRQ controller description for SH IPR-style interrupt controllers. Defines `ipr_data`, `ipr_desc`, platform IRQ setup entry points, and IRQ mode enums.
- Dependencies/integration/risks: Depends on `linux/sh_intc.h`, `irq_chip`, and board setup code. Risk is descriptor correctness: wrong `ipr_offsets`, `shift`, or `priority` values would misprogram hardware IRQ routing.
