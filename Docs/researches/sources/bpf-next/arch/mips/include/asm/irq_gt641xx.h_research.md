# Research: sources/bpf-next/arch/mips/include/asm/irq_gt641xx.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/irq_gt641xx.h`
- Purpose: fixed IRQ numbering and init/dispatch declarations for GT641xx controller interrupts.
- Important symbols/config: base-adjusted IRQ constants for DMA/timers/PCI/CPU/PCI INT lines, `gt641xx_irq_dispatch()`, `gt641xx_irq_init()`.
- Dependencies/integration/risk: numbering depends on `GT641XX_IRQ_BASE` defaulting to `8`; board code may override.
