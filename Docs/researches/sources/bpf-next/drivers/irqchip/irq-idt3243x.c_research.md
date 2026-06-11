# Research: sources/bpf-next/drivers/irqchip/irq-idt3243x.c

Source group: `group-002059-8cbe28597806`
Grouped report: `Docs/researches/groups/group-002059-8cbe28597806_research.md`

## `sources/bpf-next/drivers/irqchip/irq-idt3243x.c`
- Purpose: driver for the IDT/Renesas 79RC3243x PIC, exposing 32 child IRQs behind one parent line.
- Important symbols: `idt_pic_data`, `idt_irq_dispatch()`, linear domain creation, and a single generic chip with mask/unmask over `IDT_PIC_IRQ_MASK`.
- Dependencies/integration: OF init, chained parent IRQ, generic chip helpers, and MMIO-backed pending/mask registers.
- Risks/study notes: dispatch filters pending with `~mask_cache`, so software mask cache correctness matters; there is no explicit teardown path. Small, direct example of linear domain plus generic chip allocation.
