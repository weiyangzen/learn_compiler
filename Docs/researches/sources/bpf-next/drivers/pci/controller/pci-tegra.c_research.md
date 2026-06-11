# Research: sources/bpf-next/drivers/pci/controller/pci-tegra.c

Source group: `group-002950-68bdbbe347b6`
Grouped report: `Docs/researches/groups/group-002950-68bdbbe347b6_research.md`

## `sources/bpf-next/drivers/pci/controller/pci-tegra.c`
Large NVIDIA Tegra PCIe host controller driver spanning Tegra20 through Tegra186, with SoC-specific PHY, crossbar, link-training, power, MSI, and debugfs support. It uses a 4 KiB remapped config aperture for non-root buses and direct root-port MMIO for bus 0.

Important symbols/configuration: `struct tegra_pcie_soc` is the main per-SoC behavior table controlling lane topology, PLL/pads registers, link workarounds, MSI base encoding, clamp thresholds, Gen2 support, and PHY programming style. Core flows are config mapping in `tegra_pcie_map_bus()`, translations in `tegra_pcie_setup_translations()`, controller/power sequencing in `tegra_pcie_{power_on,enable_controller,enable_ports}`, PHY handling in `tegra_pcie_{phys_get,phy_power_on}`, MSI domain support in `tegra_pcie_msi_*`, and PM in `tegra_pcie_pm_{suspend,resume}`.

Dependencies/integration: depends on clocks, resets, regulators, per-port or legacy PHYs, Tegra powergating/cpuidle/PMC hooks, MSI parent-domain infrastructure, chained IRQs, PCI fixups, pinctrl PM states, and DT child nodes describing ports/lane counts. Integration with host bridge core is conventional after extensive SoC bring-up.

Risks: many SoC conditionals make behavior highly configuration-sensitive; partial failures during per-port enable remove ports from the list, so topology is dynamic; suspend/resume must preserve MSI/AFI/PHY ordering carefully; link training uses retry/timeouts and firmware workaround logic that can mask marginal hardware issues. MSI coherent mask is forced to 32-bit to accommodate endpoints, which matters for DMA assumptions.

Study notes: read this in layers. First understand the config-space model and AFI BAR translations. Then study power/PHY sequencing, then MSI, then SoC tables. The `parse_dt()` lane packing and `get_xbar_config()` logic explain how DT lane assignments become AFI crossbar mode.
