# Research: sources/bpf-next/arch/openrisc/include/asm/irqflags.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/openrisc/include/asm/irqflags.h`
Purpose: interrupt-enable state definitions for generic irqflag code. It defines `ARCH_IRQ_DISABLED` and `ARCH_IRQ_ENABLED` in terms of `SPR_SR_IEE|SPR_SR_TEE`, then includes generic irqflags support. Integration role: maps generic local_irq helpers onto status-register bits.
