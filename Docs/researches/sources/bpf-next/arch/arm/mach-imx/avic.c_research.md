# Research: sources/bpf-next/arch/arm/mach-imx/avic.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-imx/avic.c`
- Purpose: legacy AVIC interrupt-controller driver for older i.MX SoCs, with optional FIQ routing and suspend wake-mask support.
- Important symbols: `mxc_init_irq()`, `avic_handle_irq()`, `avic_init_gc()`, `domain`, optional `avic_set_irq_fiq()`, `IRQCHIP_DECLARE(imx_avic, ...)`.
- Dependencies/integration/risk: depends on direct AVIC MMIO, optional MX25 CCM low-power mask registers, generic irq chip/domain infrastructure, and `set_handle_irq`; it creates a legacy IRQ domain rather than hierarchical GIC-style mapping.
