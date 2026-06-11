# Research: sources/bpf-next/include/linux/irqchip/chained_irq.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irqchip/chained_irq.h`
Purpose: inline helpers for entering/exiting chained IRQ handlers. Important symbols: `chained_irq_enter()` and `chained_irq_exit()`, which choose between FastEOI and level-style mask/ack/unmask flows based on chip callbacks. Dependencies: generic IRQ core types. Risks/study notes: this is a subtle flow-control helper; correctness depends on the primary irqchip implementing callbacks consistently, especially whether `irq_eoi` is present.
