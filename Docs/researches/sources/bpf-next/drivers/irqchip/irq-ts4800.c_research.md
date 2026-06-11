# Research: sources/bpf-next/drivers/irqchip/irq-ts4800.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/irq-ts4800.c`
Purpose: simple 8-line cascaded IRQ controller for the TS-4800 FPGA. Core symbols are `struct ts4800_irq_data`, `IRQ_MASK`/`IRQ_STATUS`, mask/unmask methods over 16-bit MMIO, and `ts4800_ic_chained_handle_irq()` that scans set bits with `__ffs`. Dependencies are a platform IRQ parent, one MMIO resource, OF node, and a small linear domain. Integration role: probe masks all FPGA IRQs initially, creates the domain, and connects the parent line as a chained handler that dispatches each active child bit. Risks/study notes: no ack operation exists, so clearing is presumably handled in child peripherals or by status semantics outside this file; a zero status during parent interrupt is treated as bad IRQ.
