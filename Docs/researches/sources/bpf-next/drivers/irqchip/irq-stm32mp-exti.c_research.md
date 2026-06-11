# Research: sources/bpf-next/drivers/irqchip/irq-stm32mp-exti.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/irq-stm32mp-exti.c`
Purpose: STM32MP hierarchical EXTI driver with parent forwarding, secure-event filtering, optional hwspinlock coordination, and SoC-specific mapping tables. Key symbols include `stm32mp_exti_chip` vs `stm32mp_exti_chip_direct`, `stm32mp_exti_domain_alloc()`, the hard-coded `desc_irqs` tables for MP1/MP13, `stm32mp_exti_check_rif()` for CID-based reservation, and suspend/resume paths using cached mask/trigger state. Dependencies are a parent GIC domain, DT match data, optional `interrupts-extended`, optional hwspinlock, and PM hooks. Integration role: each EXTI line is exposed as a hierarchical IRQ; depending on the `trg` bit it is handled locally or passed through to parent chip ops, while secure/CID-reserved lines are rejected. Risks/study notes: DT-provided `interrupts-extended` overrides the internal descriptor table; raw-spinlock plus hwspinlock sequencing is central for SMP/remote-core safety; secure reservation is checked both via `seccfgr` and optional RIF CID registers.
