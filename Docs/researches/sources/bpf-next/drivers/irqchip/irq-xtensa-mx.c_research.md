# Research: sources/bpf-next/drivers/irqchip/irq-xtensa-mx.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/irq-xtensa-mx.c`
Purpose: Xtensa MX interrupt distributor driver extending the built-in Xtensa model with external interrupt routing and per-CPU affinity. Important symbols are the special hwirq ranges (`HW_IRQ_IPI_COUNT`, `HW_IRQ_MX_BASE`), per-CPU `cached_irq_mask`, custom map/xlate logic for IPIs and external interrupts, and affinity programming through `MIROUT`. Dependencies are Xtensa architecture register helpers (`set_er`, `xtensa_set_sr`), root irqdomain creation, and OF-compatible `cdns,xtensa-mx`. Integration role: it creates a root domain, sets default routing to CPU0, manages interrupt masks in CPU registers or MX enable registers depending on source class, and supports per-CPU IPI handling. Risks/study notes: masking/unmasking behavior branches on whether a source is external and above the MX base; retrigger only works for software interrupt types.
