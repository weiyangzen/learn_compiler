# Research: sources/bpf-next/include/linux/irq_sim.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irq_sim.h`
Purpose: framework for simulated IRQ domains whose interrupts can be requested like normal IRQs and triggered from process context. Important symbols: `struct irq_sim_ops` notification hooks, creation helpers `irq_domain_create_sim*()` and devm variants, and `irq_domain_remove_sim()`. Dependencies: device/fwnode/irqdomain infrastructure. Risks/study notes: this is clearly test/scaffolding-oriented; the optional request/release callbacks suggest integration code can track consumers, but teardown/lifetime correctness depends on the unseen irqdomain implementation.
