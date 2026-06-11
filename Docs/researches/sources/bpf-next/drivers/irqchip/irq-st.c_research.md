# Research: sources/bpf-next/drivers/irqchip/irq-st.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/irq-st.c`
Purpose: configuration-only driver that programs ST syscfg registers to route selected devices onto A9 IRQ/FIQ channels. Important symbols are `struct st_irq_syscfg`, the enable/select bit macros, `st_irq_xlate()` which maps DT enumerations to bitfields, and `st_irq_syscfg_enable()` which consumes `st,irq-device`, `st,fiq-device`, and optional `st,invert-ext`. Dependencies are a syscon regmap found through the `st,syscfg` phandle and SoC match data that provides the syscfg register offset. Integration role: there is no irqdomain here; it is an early platform driver that only pushes routing policy into shared system configuration registers and reapplies it on resume. Risks/study notes: both device arrays must have exactly two entries, and invalid numeric device IDs fail probe.
