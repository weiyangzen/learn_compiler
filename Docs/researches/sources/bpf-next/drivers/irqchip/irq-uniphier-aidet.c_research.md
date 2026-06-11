# Research: sources/bpf-next/drivers/irqchip/irq-uniphier-aidet.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/irq-uniphier-aidet.c`
Purpose: Socionext UniPhier AIDET hierarchical inverter block that adapts active-low/falling sources to a parent GIC expecting active-high/rising semantics. Important symbols are `uniphier_aidet_detconf_update()`, `uniphier_aidet_irq_set_type()`, the hierarchy domain allocator translating falling/low into rising/high for the parent, and PM save/restore of `DETCONF` registers. Dependencies are DT parent domain lookup, one MMIO resource, GIC-like parent assumptions, and noirq PM hooks. Integration role: it exposes up to 256 child lines, flips hardware inverter bits per line, and forwards normalized trigger types to the parent. Risks/study notes: only 1 IRQ per alloc is supported; parent is hard-coded as GIC-style SPI in `parent_fwspec`, so this file is not generic across parent types.
