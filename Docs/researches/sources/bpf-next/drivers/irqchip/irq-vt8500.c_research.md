# Research: sources/bpf-next/drivers/irqchip/irq-vt8500.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/irq-vt8500.c`
Purpose: VT8500/WM8505/WM8650 interrupt controller driver supporting both primary and chained configurations. Important symbols are `struct vt8500_irq_data`, per-line destination control (`VT8500_ICDC`), `vt8500_irq_set_type()`, primary vs chained handlers, and hardware init enabling rotating IRQ priority. Dependencies are DT early init, ARM exception hooks, and one or more parent IRQs for chained mode. Integration role: it creates a 64-line linear domain, initializes all sources as disabled/routed to IRQ, and either becomes the CPU’s main `handle_irq` or cascades under a parent. Risks/study notes: lowest-priority IRQ 63 is ambiguous and the handler double-checks status; trigger support is limited and rejects low-level interrupts.
