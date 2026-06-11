# Research: sources/bpf-next/drivers/irqchip/irq-nvic.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-nvic.c`
- Purpose: ARMv7-M NVIC integration using generic chips and direct exception-vector dispatch.
- Important symbols: `nvic_handle_irq()`, `nvic_irq_domain_alloc()`, `nvic_of_init()`, register offsets `NVIC_ISER/ICER/IPR`.
- Dependencies/integration: OF-only init, linear domain sized from `ICTR`, generic-chip bank allocation, top-level exception handler from SCB `ICSR.VECTACTIVE`.
- Risks: only external IRQs are modeled (`VECTACTIVE - 16`); driver maps MMIO base from DT but also reads some SCB registers from fixed system addresses; last NVIC bank can be partial but generic-chip sizing is banked in 32s.
- Study notes: EOI is a no-op because ARMv7-M exception return performs completion; priority registers are zeroed globally during init.
