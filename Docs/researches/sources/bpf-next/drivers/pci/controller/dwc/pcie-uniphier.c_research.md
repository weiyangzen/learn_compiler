# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-uniphier.c

Source group: `group-002948-617acbd25530`
Grouped report: `Docs/researches/groups/group-002948-617acbd25530_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-uniphier.c`
- Purpose: UniPhier root-complex driver using DWC host core plus SoC link-glue control and a custom INTx chained IRQ domain.
- Important symbols/configuration: `struct uniphier_pcie` holds DWC state, link-glue base, clock/reset/PHY, and `intx_irq_domain`. `uniphier_pcie_init_rc()` sets RC mode, AUX power detect, PERST sequencing, and disables LTSSM until ready. `uniphier_pcie_irq_handler()` services debug status and dispatches INTx status bits through the IRQ domain.
- Dependencies: DWC host core, clock/reset/PHY, OF IRQ parsing of `legacy-interrupt-controller`, IRQ domain/chained IRQ APIs, and link glue registers for LTSSM and status.
- Integration role: Probe enables clock/reset/PHY and RC glue sequencing, assigns host ops, then calls `dw_pcie_host_init()`. Host init creates the INTx domain from the child interrupt-controller node and enables the controller’s debug/INTx interrupt masks.
- Risks: No explicit remove path, so cleanup is limited. `uniphier_pcie_host_enable()` calls `phy_init()` but never `phy_power_on()`, which may be correct for this PHY API contract but is worth checking against platform PHY implementation. INTx setup hard-fails if the child interrupt-controller node is absent.
- Study notes: Compare with the EP driver: both share similar LTSSM and glue control but diverge on interrupt model and PERST ownership.
