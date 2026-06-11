# Research: sources/bpf-next/drivers/irqchip/irq-ixp4xx.c

Source group: `group-002059-8cbe28597806`
Grouped report: `Docs/researches/groups/group-002059-8cbe28597806_research.md`

## `sources/bpf-next/drivers/irqchip/irq-ixp4xx.c`
- Purpose: primary interrupt controller for Intel IXP4xx SoCs, with 32-IRQ and 64-IRQ variants.
- Important symbols: singleton `ixirq`, `ixp4xx_irq_setup()`, `ixp4xx_handle_irq()`, `ixp4xx_irq_mask()/unmask()`, and the hierarchical linear domain allocator.
- Dependencies/integration: OF init, arch exception handler installation, direct MMIO access to ICIP/ICMR/ICLR registers, and optional GPIO child irqchips above this domain.
- Risks/study notes: no separate ACK operation because this controller is treated as level/high only; type-setting is intentionally restrictive. The domain is hierarchical specifically so downstream GPIO irqchips can sit beneath it cleanly.
