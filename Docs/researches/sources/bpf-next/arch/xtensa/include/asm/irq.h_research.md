# Research: sources/bpf-next/arch/xtensa/include/asm/irq.h

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/irq.h`
Purpose: IRQ numbering and irqdomain helpers.
Key pieces: derives `NR_IRQS` from core interrupts plus platform extras; `XTENSA_PIC_LINUX_IRQ`; translation/mapping helper declarations.
Integration/risk/study: IRQ space includes a +1 offset convention for PIC IRQs, which matters when comparing Linux IRQs to hardware numbers.
