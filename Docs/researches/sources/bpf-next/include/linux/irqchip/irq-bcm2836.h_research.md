# Research: sources/bpf-next/include/linux/irqchip/irq-bcm2836.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irqchip/irq-bcm2836.h`
Purpose: register definitions for the BCM2836 local interrupt controller used on Raspberry Pi 2-class systems. Important symbols: MMIO offsets for local control/routing, mailbox/timer interrupt control, pending registers, mailbox set/clear registers, and local IRQ bit numbers like `LOCAL_IRQ_MAILBOX0` and `LOCAL_IRQ_GPU_FAST`. Dependencies: none beyond plain macro consumers. Risks/study notes: comments are valuable here because register semantics are encoded only in prose; this file is purely hardware-address metadata.
