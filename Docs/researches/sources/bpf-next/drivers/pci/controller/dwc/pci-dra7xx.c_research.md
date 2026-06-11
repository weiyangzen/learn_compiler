# Research: sources/bpf-next/drivers/pci/controller/dwc/pci-dra7xx.c

Source group: `group-002946-f2a42675778a`
Grouped report: `Docs/researches/groups/group-002946-f2a42675778a_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pci-dra7xx.c`
- Purpose: TI DRA7xx DesignWare PCIe glue driver supporting both RC and EP modes, plus TI wrapper interrupt handling and PHY/control-register programming.
- Important symbols/configuration:
  - `struct dra7xx_pcie` holds wrapper MMIO base, PHY array, IRQ domain, optional clock, and selected `dw_pcie_device_mode`.
  - TI wrapper registers drive link state, wrapper/MSI interrupt status, device type, PHY status, INTx/MSI transmission.
  - OF match data (`struct dra7xx_pcie_of_data`) selects RC vs EP and lane-selection bit masks for different compatibles.
- Dependencies:
  - DesignWare core via `struct dw_pcie`, `dw_pcie_host_init()`, `dw_pcie_ep_init()`, MSI helpers, linkup notification.
  - DT resources `ti_conf`, `rc_dbics`/`ep_dbics`/`ep_dbics2`, PHYs named `pcie-phyN`, optional GPIO reset, syscon phandles for errata/lane-select handling.
  - Linux IRQ domain/chained IRQ infrastructure for legacy INTx multiplexed through MSI wrapper state.
- Integration role:
  - RC path initializes chained MSI/INTx handling, DBI resource, and host ops.
  - EP path initializes endpoint DBI windows, EPC features, INTx/MSI raise callbacks, and notifies endpoint controller framework.
  - Suspend/resume toggles RC MSE and powers PHYs off/on in noirq phase.
- Risks:
  - `dra7xx_pcie_handle_msi_irq()` loops up to 1000 iterations to drain wrapper status; persistent interrupt flood degrades behavior and only warns.
  - Two-lane setup falls back silently to x1 if syscon update fails.
  - Several failures after `clk_prepare_enable()` return early without explicit clock disable in probe; shutdown does disable it, but probe unwind is asymmetric.
  - Wrapper INTx handler `switch (reg)` only handles pure `MSI` or pure single/batched INTx bit patterns; mixed status combinations are not explicitly decoded.
- Study notes: key platform-specific logic is not in DesignWare DBI space but in TI wrapper registers and syscon workarounds (`ti,syscon-unaligned-access`, `ti,syscon-lane-sel`).
