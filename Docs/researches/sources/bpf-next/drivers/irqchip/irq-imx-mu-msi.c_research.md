# Research: sources/bpf-next/drivers/irqchip/irq-imx-mu-msi.c

Source group: `group-002059-8cbe28597806`
Grouped report: `Docs/researches/groups/group-002059-8cbe28597806_research.md`

## `sources/bpf-next/drivers/irqchip/irq-imx-mu-msi.c`
- Purpose: uses the NXP/Freescale Message Unit as a 4-vector MSI controller.
- Important symbols: `imx_mu_msi`, per-SoC `imx_mu_dcfg` register-layout tables, `imx_mu_msi_parent_chip`, `imx_mu_msi_domain_irq_alloc()/free()`, and the msi-lib parent ops.
- Dependencies/integration: runtime PM, optional PM domains for processor sides A/B, chained parent IRQ handling, and MSI library helpers. The parent MSI domain is created with `msi_create_parent_irq_domain()`.
- Risks/study notes: capacity is only `IMX_MU_CHANS == 4`; affinity is explicitly unsupported; masking/unmasking works by toggling receive interrupt enable bits. Good study file for a compact mailbox-backed MSI implementation and for versioned register-layout abstraction.
