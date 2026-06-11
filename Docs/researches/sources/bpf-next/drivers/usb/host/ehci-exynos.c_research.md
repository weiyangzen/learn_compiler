# Research: sources/bpf-next/drivers/usb/host/ehci-exynos.c

Source group: `group-003431-0b76196b8105`
Grouped report: `Docs/researches/groups/group-003431-0b76196b8105_research.md`

## `sources/bpf-next/drivers/usb/host/ehci-exynos.c`
- Purpose: Samsung Exynos EHCI platform driver handling PHY discovery, VBUS GPIO, clocking, DMA burst tuning, and legacy DT quirks.
- Important symbols/config: `exynos_ehci_hcd` stores `clk`, saved `of_node`, up to three PHYs, and `legacy_phy`; `exynos_ehci_get_phy()` supports both modern `phys` bindings and legacy child-node bindings; DMA burst tuning writes `EHCI_INSNREG00_ENABLE_DMA_BURST`.
- Dependencies/integration: builds atop generic EHCI through `ehci_init_driver()`, uses platform resources, DT compatible `samsung,exynos4210-ehci`, generic PHY framework, GPIO descriptors, and PM ops that gate clock and PHY power around EHCI suspend/resume.
- Risks: probe temporarily clears `pdev->dev.of_node` for legacy PHY layouts, so cleanup symmetry matters; PHY enable rollback is manual; hard-coded `PHY_NUMBER` limits supported PHY slots.
- Study notes: this file is mostly resource/PHY orchestration; controller runtime stays in the generic EHCI core.
