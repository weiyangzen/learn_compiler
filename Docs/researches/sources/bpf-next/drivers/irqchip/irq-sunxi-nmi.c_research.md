# Research: sources/bpf-next/drivers/irqchip/irq-sunxi-nmi.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/irq-sunxi-nmi.c`
Purpose: standalone Allwinner NMI controller driver supporting multiple register layouts across SoCs. Important symbols are `struct sunxi_sc_nmi_data` tables for sun6i/sun7i/sun9i/sun55i, `sunxi_sc_nmi_set_type()`, the generic-chip dual chip-types for level vs edge, and the chained top handler dispatching single child IRQ 0. Dependencies are DT early init, generic-chip framework, one parent IRQ, and per-compatible register offsets plus optional nonzero `enable_val`. Integration role: it creates a one-IRQ domain, maps MMIO, disables and clears the NMI block, then cascades the parent interrupt into the generic-chip child IRQ. Risks/study notes: only one source exists, but two chip types are installed to support edge/level switching; `sun55i_a523` uses a different enable bit encoding (`BIT(31)`).
