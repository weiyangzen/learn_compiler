# Research: sources/bpf-next/drivers/pci/controller/dwc/Kconfig

Source group: `group-002945-36ecce55c0bb`
Grouped report: `Docs/researches/groups/group-002945-36ecce55c0bb_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/Kconfig`
- Purpose: top-level menu for DesignWare-based PCIe controller drivers.
- Important configuration: common toggles `PCIE_DW`, `PCIE_DW_HOST`, `PCIE_DW_EP`, `PCIE_DW_DEBUGFS`, then many SoC wrappers such as `PCIE_AL`, `PCI_MESON`, `PCI_IMX6_*`, `PCI_LAYERSCAPE*`, `PCIE_QCOM*`, `PCIE_TEGRA194*`, `PCIE_STM32_*`, `PCI_KEYSTONE_*`, and others.
- Dependencies/integration: most host drivers depend on `PCI_MSI` and select `PCIE_DW_HOST`; endpoint variants depend on `PCI_ENDPOINT` and select `PCIE_DW_EP`. Some also pull in shared infrastructure like `PCI_HOST_COMMON`, `IRQ_MSI_LIB`, `REGMAP_MMIO`, or `PCI_PWRCTRL_GENERIC`.
- Risks/study notes: this file shows how broadly the DW core is reused. `PCIE_DW_DEBUGFS` is conditional on either host or endpoint support being enabled, indicating the debugfs layer sits atop shared core state rather than a single glue driver.
