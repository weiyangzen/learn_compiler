# Research: sources/bpf-next/arch/arm/include/asm/irq_work.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/irq_work.h`
Purpose: tells generic irq_work whether ARM has a dedicated interrupt path for remote wakeup. `arch_irq_work_has_interrupt()` simply returns `is_smp()`. Integration role is generic irq_work policy tuning. Risks/study: UP builds fall back to non-interrupt behavior.
