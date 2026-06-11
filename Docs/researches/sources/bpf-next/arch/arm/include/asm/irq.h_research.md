# Research: sources/bpf-next/arch/arm/include/asm/irq.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/irq.h`
Purpose: ARM IRQ numbering and entry declarations. Important symbols are `NR_IRQS_LEGACY`, sparse-IRQ handling, `NO_IRQ`, `handle_IRQ()`, SMP backtrace trigger API, and `nr_legacy_irqs()`. Integration role is the base IRQ arch interface used by generic interrupt code and machine headers. Risks/study: total `NR_IRQS` may come from machine headers unless sparse IRQ is enabled.
