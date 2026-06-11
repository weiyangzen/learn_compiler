# Research: sources/bpf-next/drivers/irqchip/irq-aspeed-scu-ic.c

Source group: `group-002056-2a40ce57cf47`
Grouped report: `Docs/researches/groups/group-002056-2a40ce57cf47_research.md`

## `sources/bpf-next/drivers/irqchip/irq-aspeed-scu-ic.c`
- Purpose: irqchip for Aspeed SCU-integrated interrupt controllers across AST24xx/25xx/26xx/27xx, supporting both combined enable/status and split IER/ISR layouts.
- Important symbols: `struct aspeed_scu_ic_variant`, `struct aspeed_scu_ic`, split vs combined handlers/mask ops, `aspeed_scu_ic_find_variant()`, `aspeed_scu_ic_of_init_common()`.
- Dependencies/integration: driven by per-compatible variant tables, DT MMIO/IRQ setup, chained parent IRQ, and a linear irqdomain sized by the variant.
- Behavior notes: older variants multiplex enable bits in low register half and status bits in high half; AST2700 variants use split registers and different IRQ counts/shifts.
- Risks/study notes: correctness depends heavily on variant metadata (`irq_shift`, `irq_enable`, `ier`, `isr`); affinity is explicitly unsupported.
