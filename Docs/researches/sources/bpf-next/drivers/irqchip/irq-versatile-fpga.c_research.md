# Research: sources/bpf-next/drivers/irqchip/irq-versatile-fpga.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/irq-versatile-fpga.c`
Purpose: support for ARM Versatile FPGA-based secondary interrupt controllers, either cascaded or installed as the top-level handler. Key symbols are `struct fpga_irq_data`, the global static controller array, chained/top-level handlers (`fpga_irq_handle`, `fpga_handle_irq`), and `valid-mask`/`clear-mask` DT properties. Dependencies are ARM exception hooks, OF early init, and optionally parent IRQs or direct `set_handle_irq()`. Integration role: each FPGA block gets a linear domain and a valid-source mask; chained mode dispatches a single controller, while primary mode loops all registered controllers until none report pending IRQs. Risks/study notes: memory for controllers is static and bounded by `CONFIG_VERSATILE_FPGA_IRQ_NR`; invalid IRQ sources are left unmapped deliberately.
