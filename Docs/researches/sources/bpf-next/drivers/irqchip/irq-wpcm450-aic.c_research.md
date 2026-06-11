# Research: sources/bpf-next/drivers/irqchip/irq-wpcm450-aic.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/irq-wpcm450-aic.c`
Purpose: primary Nuvoton WPCM450 AIC driver with 32 IRQs and a CPU-level exception handler. Key symbols are `wpcm450_aic_init_hw()`, `wpcm450_aic_handle_irq()`, simple mask/unmask/eoi methods, and the linear domain mapping each hwirq to `handle_fasteoi_irq`. Dependencies are DT early init, direct MMIO, and ARM exception plumbing. Integration role: init masks all sources, resets controller state, programs all sources as high-level with lowest priority value, then installs the top-level IRQ handler and domain. Risks/study notes: `irq_set_type()` currently rejects anything except high-level, even though hardware comments say other modes exist; no explicit failure check is done after `irq_domain_create_linear()`.
