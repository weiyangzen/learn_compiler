# Research: sources/bpf-next/drivers/irqchip/irq-sp7021-intc.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/irq-sp7021-intc.c`
Purpose: Sunplus SP7021 interrupt controller with 224 lines, two external parent interrupts, and a GPIO edge-trigger workaround. Key symbols are the global `sp_intc` singleton, register-group macros, per-GPIO workaround state bits, `sp_intc_set_type()`, and `sp_intc_handle_ext_cascaded()` which drains external groups. Dependencies are DT MMIO mappings, two parent IRQs parsed from the node, and a linear irqdomain. Integration role: the block multiplexes many internal lines onto `EXT_INT0/1`, provides per-line type/polarity/mask programming, and uses chained handlers to dispatch child IRQs. Risks/study notes: GPIO_INT0-7 edge mode is intentionally emulated by switching to level mode and toggling polarity during ack/dispatch; `irq_set_chip_data()` stores `&sp_intc_chip` instead of controller state, which is unusual but harmless because callbacks use the global singleton.
