# Research: sources/bpf-next/drivers/irqchip/irq-mchp-eic.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-mchp-eic.c`
- Purpose: Microchip SAMA7G5 external interrupt controller with 2 lines, hierarchical over GIC and clock-aware suspend support.
- Important symbols: `struct mchp_eic`, `mchp_eic_irq_mask/unmask/set_type/set_wake`, `mchp_eic_domain_alloc()`, suspend/resume syscore hooks, `IRQCHIP_PLATFORM_DRIVER_*`.
- Dependencies/integration: reads parent IRQ specs from DT, builds parent `GIC_SPI` fwspecs, programs SCFG polarity/level bits locally, and manages `pclk`.
- Risks: singleton global `eic`; only 2 interrupts supported; clock disable on suspend depends on no wake sources being armed; falling/low types are emulated by local polarity inversion while parent remains rising/high.
- Study notes: the split between child-visible trigger type and parent-visible trigger type is explicit in both `irq_set_type` and `domain_alloc`.
