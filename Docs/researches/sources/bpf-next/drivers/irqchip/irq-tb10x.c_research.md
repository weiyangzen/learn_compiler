# Research: sources/bpf-next/drivers/irqchip/irq-tb10x.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/irq-tb10x.c`
Purpose: Abilis TB10x interrupt controller driver built on generic-chip infrastructure for 32 lines. Key symbols are the register definitions, `tb10x_irq_set_type()` which programs source mode/polarity registers, the chained cascade helper, and DT init that requests the MMIO region and allocates generic chips. Dependencies are DT memory/interrupt resources, generic-chip helpers, and one or more parent IRQs listed on the controller node. Integration role: it exposes a linear domain of 32 IRQs, installs both level and edge chip types, and cascades each parent interrupt into `generic_handle_domain_irq()`. Risks/study notes: type programming always clears pending status after reconfiguration; resource ownership is manual (`request_mem_region`/`ioremap`) because this is early IRQCHIP init, not a platform driver.
