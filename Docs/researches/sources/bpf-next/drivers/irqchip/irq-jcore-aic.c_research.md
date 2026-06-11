# Research: sources/bpf-next/drivers/irqchip/irq-jcore-aic.c

Source group: `group-002059-8cbe28597806`
Grouped report: `Docs/researches/groups/group-002059-8cbe28597806_research.md`

## `sources/bpf-next/drivers/irqchip/irq-jcore-aic.c`
- Purpose: J-Core cpu-local AIC1/AIC2 domain setup for local interrupt vectors.
- Important symbols: `handle_jcore_irq()` wrapper that chooses percpu vs non-percpu handling at runtime, `jcore_aic_irqdomain_map()`, global `jcore_aic` chip, and AIC1 priority initialization through `JCORE_AIC1_INTPRI_REG`.
- Dependencies/integration: OF legacy domain allocation, per-CPU MMIO mapping for AIC1 initialization, and fixed hardware IRQ ranges (`16..127` or `64..127` depending on compatible).
- Risks/study notes: dummy mask/unmask callbacks are required only to satisfy the irqchip API; hardware masking is effectively CPU-global, not per-source. This file is mostly about domain plumbing and Linux handler choice, not deep controller control.
