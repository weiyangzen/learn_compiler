# Research: sources/bpf-next/drivers/irqchip/irq-imx-gpcv2.c

Source group: `group-002059-8cbe28597806`
Grouped report: `Docs/researches/groups/group-002059-8cbe28597806_research.md`

## `sources/bpf-next/drivers/irqchip/irq-imx-gpcv2.c`
- Purpose: i.MX GPCv2 wakeup/mask controller layered on top of the parent GIC as a hierarchical domain.
- Important symbols: `gpcv2_irqchip_data`, IMR register selection via `gpcv2_idx_to_reg()`, custom mask/unmask/set_wake callbacks, syscore save/restore, and `imx_gpcv2_domain_alloc()`.
- Dependencies/integration: requires a parent irqdomain, uses OF compatibility data to decide core count, registers itself as default domain, and deliberately avoids propagating wake to the parent GIC.
- Risks/study notes: wakeup bit polarity is inverted in stored masks, so the code reads more clearly than the hardware. The singleton `imx_gpcv2_instance` and the `OF_POPULATED` reset are notable integration choices because this irqchip coexists with later GPC power-domain probing.
