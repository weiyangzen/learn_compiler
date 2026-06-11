# Research: sources/bpf-next/drivers/irqchip/irq-omap-intc.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-omap-intc.c`
- Purpose: OMAP2/3/AM33xx-style top-level interrupt controller, supporting both legacy and linear-domain setups depending on SoC compatibility.
- Important symbols: register helpers `intc_readl/writel`, context save/restore functions, `omap_ack_irq()`, `omap_irq_soft_reset()`, `omap_alloc_gc_of()/legacy()`, `omap_intc_handle_irq()`, `intc_of_init()`.
- Dependencies/integration: installs top-level exception handler, uses generic-chip for MIR banks, and has explicit legacy path because some old DMA code depends on legacy IRQ numbering.
- Risks: split legacy/OF behavior is compatibility-driven and nonuniform; spurious IRQ handling depends on re-acking controller state; saved MIR comment says MIRs are restored elsewhere, so local context restore is partial by design.
- Study notes: this file is half irqchip and half SoC power-management glue; understanding why OMAP2/3 still use legacy domains is important for downstream consumers.
