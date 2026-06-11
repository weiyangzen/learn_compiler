# Research: sources/bpf-next/arch/powerpc/platforms/44x/uic.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/44x/uic.c`
Purpose: implementation of the PPC4xx Universal Interrupt Controller as an irqchip/irqdomain layer, including cascaded secondary UIC support. Important symbols: `struct uic`, IRQ chip ops (`uic_unmask_irq`, `uic_mask_irq`, `uic_mask_ack_irq`, `uic_set_irq_type`), domain setup in `uic_init_one()`, chained handler `uic_irq_cascade()`, tree initialization in `uic_init_tree()`, and top-level fetch in `uic_get_irq()`. Dependencies include DCR I/O, OF interrupt-controller nodes, generic IRQ domain APIs, and PowerPC irq entry glue. Integration role: machine files call `uic_init_tree`/`uic_get_irq` to make UIC-backed DT interrupts visible to Linux. Risks/study notes: semantics differ for level vs edge ACKing and are carefully encoded; any DT mismatch in `cell-index`, `dcr-reg`, or cascade interrupt topology breaks the hierarchy early.
