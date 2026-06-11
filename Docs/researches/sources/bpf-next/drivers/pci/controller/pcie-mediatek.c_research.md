# Research: sources/bpf-next/drivers/pci/controller/pcie-mediatek.c

Source group: `group-002952-23ac3cb66154`
Grouped report: `Docs/researches/groups/group-002952-23ac3cb66154_research.md`

## `sources/bpf-next/drivers/pci/controller/pcie-mediatek.c`
- Purpose: MediaTek PCIe root-complex driver covering multiple SoC generations, with separate config-space access paths for v1 and v2 hardware, per-port bring-up, IRQ/INTx/MSI setup, runtime PM, and suspend/resume.
- Important symbols/configuration: `struct mtk_pcie_soc` selects `ops`, `startup`, `setup_irq`, and quirk bits like `MTK_PCIE_FIX_CLASS_ID`, `MTK_PCIE_FIX_DEVICE_ID`, `MTK_PCIE_NO_MSI`, `MTK_PCIE_SKIP_RSTB`. `struct mtk_pcie_port` holds per-port clocks/resets/PHY/IRQ domains. V2 config TLP programming is built around `PCIE_CFG_HEADER{0,1,2}`, `PCIE_APP_TLP_REQ`, and `mtk_pcie_check_cfg_cpld()`.
- Dependencies: Linux PCI host bridge core, OF/device-tree helpers, clocks/resets/PHY, `regmap`/`syscon` for shared configuration registers, irqdomain/MSI library, runtime PM.
- Integration role: `mtk_pcie_probe()` allocates a `pci_host_bridge`, parses ports from DT, powers the subsystem, enables live ports, assigns `host->ops`, then calls `pci_host_probe()`. SoC match data selects the generation-specific behavior and quirks.
- Risks: `mtk_pcie_enable_port()` frees/removes ports on link failure, so later code must tolerate the port list shrinking dynamically. MSI address generation uses `virt_to_phys(port->base + PCIE_MSI_VECTOR)`, explicitly limited to 32-bit on some SoCs. `host->msi_domain = !!(pcie->soc->quirks & MTK_PCIE_NO_MSI);` looks easy to misread because it stores a boolean in a field usually carrying a domain pointer.
- Study notes: Compare `mtk_pcie_startup_port()` vs `mtk_pcie_startup_port_v2()` first; that split explains most register differences. The v2 IRQ path is self-contained and worth tracing from `mtk_pcie_setup_irq()` to `mtk_pcie_intr_handler()`.
