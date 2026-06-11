# Research: sources/bpf-next/arch/arm/include/asm/hardirq.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/hardirq.h`
Purpose: ARM hardirq arch hooks. It sets `__ARCH_IRQ_EXIT_IRQS_DISABLED`, aliases `ack_bad_irq`, and includes the generic hardirq implementation. Integration role is small arch customization of IRQ core behavior. Risk/study: actual bad-IRQ behavior is provided elsewhere.
