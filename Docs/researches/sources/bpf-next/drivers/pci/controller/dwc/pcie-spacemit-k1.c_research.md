# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-spacemit-k1.c

Source group: `group-002948-617acbd25530`
Grouped report: `Docs/researches/groups/group-002948-617acbd25530_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-spacemit-k1.c`
- Purpose: SpacemiT K1 DesignWare root-complex driver with PMU/syscon-backed reset and link control rather than dedicated PCIe controller registers alone.
- Important symbols/configuration: `struct k1_pcie` combines DWC, a PHY, link register base, and a PMU regmap plus offset. `k1_pcie_init()` performs soft reset, app clock/reset enable, vendor/device ID override, PERST timing, RC mode selection, PHY init, and ASPM L1 disable workaround. `k1_pcie_start_link()` clears PHY hold reset, enables LTSSM, and enables MSI/top-level interrupts.
- Dependencies: DWC host ops, syscon/regmap phandle `spacemit,apmu`, runtime PM without callbacks, one child root-port node for PHY lookup, reset/clock bulk arrays stored inside `dw_pcie`, and a `vpcie3v3` regulator.
- Integration role: Probe pre-holds PHY reset in PMU, enables 3.3V supply, parses the single root-port PHY, then uses `dw_pcie_host_init()` with custom host init/deinit and start/stop link callbacks. PMU bits provide PERST, LTSSM, RC/EP mode, and PHY reset control outside DBI space.
- Risks: Comments and bit semantics around PERST assertion/deassertion are slightly confusing versus active-high register naming, so polarity bugs would be easy. `k1_pcie_disable_aspm_l1()` is explicitly a workaround for observed NVMe issues, indicating unresolved interoperability. The code assumes exactly one root-port child.
- Study notes: This file is notable because much of the controller lifecycle is driven through a syscon register map rather than PCIe-local MMIO.
