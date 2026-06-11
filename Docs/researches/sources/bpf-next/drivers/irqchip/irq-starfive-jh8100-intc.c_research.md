# Research: sources/bpf-next/drivers/irqchip/irq-starfive-jh8100-intc.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/irq-starfive-jh8100-intc.c`
Purpose: StarFive JH8100 external interrupt controller that fans 32 source bits into one parent interrupt. Core symbols are `struct starfive_irq_chip`, mask/unmask helpers around `STARFIVE_INTC_SRC0_MASK`, the chained handler reading `SRC0_INT`, and clock/reset bring-up in probe. Dependencies are DT MMIO, reset control, one clock, a parent IRQ, and a linear irqdomain. Integration role: after deasserting reset and enabling the clock, it creates child IRQ mappings and dispatches set bits from the status register, clearing each source by pulsing `SRC0_CLEAR`. Risks/study notes: cleanup is manual and probe-only; there is no remove path, so lifetime is assumed permanent. Status handling uses read-modify-write helpers under a raw spinlock for mask state, but clear pulses during dispatch are not locked.
