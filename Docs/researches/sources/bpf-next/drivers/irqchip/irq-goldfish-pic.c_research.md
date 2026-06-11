# Research: sources/bpf-next/drivers/irqchip/irq-goldfish-pic.c

Source group: `group-002059-8cbe28597806`
Grouped report: `Docs/researches/groups/group-002059-8cbe28597806_research.md`

## `sources/bpf-next/drivers/irqchip/irq-goldfish-pic.c`
- Purpose: simple cascaded PIC for the MIPS Goldfish platform, exporting 32 child IRQs.
- Important symbols: `goldfish_pic_data`, `goldfish_pic_cascade()`, fixed register offsets, and a legacy IRQ domain starting at Linux IRQ base 8.
- Dependencies/integration: OF-only early init, generic chip support, chained parent IRQ handling, and direct MMIO reads of the pending bitmap.
- Risks/study notes: fixed legacy IRQ numbering (`GFPIC_IRQ_BASE`) is part of the interface; the handler just drains `IRQ_PENDING` and relies on generic chip mask/unmask support. Minimal driver, useful as a reference for a small cascaded controller.
