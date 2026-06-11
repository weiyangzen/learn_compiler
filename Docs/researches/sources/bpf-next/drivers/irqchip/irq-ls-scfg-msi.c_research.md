# Research: sources/bpf-next/drivers/irqchip/irq-ls-scfg-msi.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-ls-scfg-msi.c`
- Purpose: Freescale Layerscape SCFG MSI controller, allocating MSI vectors from MSIR blocks and forwarding them via chained GIC IRQs.
- Important symbols: `struct ls_scfg_msi`, `struct ls_scfg_msir`, boot param `lsmsi`, `ls_scfg_msi_compose_msg()`, `ls_scfg_msi_set_affinity()`, `ls_scfg_msi_domain_irq_alloc/free()`, `ls_scfg_msi_irq_handler()`, `ls_scfg_msi_setup_hwirq()`.
- Dependencies/integration: creates a parent MSI domain with `msi_lib_init_dev_msi_info`; uses `iommu_dma_prepare_msi()`, OF IRQ count for MSIR count, and chained handlers per MSIR register.
- Risks: affinity mode changes allocation semantics and depends on CPU/MSIR count matching; `for_each_set_bit_from(pos, &val, size)` operates on a local scalar bitmap, so bit ordering logic matters; probe ignores return value of `ls_scfg_msi_setup_hwirq()`.
- Study notes: hardware hwirq encoding combines bit index and MSIR/shared-register-select using `ibs_shift`; that encoding is central to understanding dispatch and message composition.
