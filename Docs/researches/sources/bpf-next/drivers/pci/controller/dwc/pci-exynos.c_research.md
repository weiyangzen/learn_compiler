# Research: sources/bpf-next/drivers/pci/controller/dwc/pci-exynos.c

Source group: `group-002946-f2a42675778a`
Grouped report: `Docs/researches/groups/group-002946-f2a42675778a_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pci-exynos.c`
- Purpose: Samsung Exynos host-only DesignWare glue driver with ELBI-side reset, DBI sideband access, PHY/regulator sequencing, and simple interrupt pulse clearing.
- Important symbols/configuration:
  - `struct exynos_pcie` embeds `struct dw_pcie`, bulk clocks, one PHY, and two regulators (`vdd18`, `vdd10`).
  - DBI accesses are wrapped by `exynos_pcie_sideband_dbi_[rw]_mode()` because DBI enable lives in ELBI sideband registers.
  - Own config ops override root-bus DBI reads/writes through `exynos_pci_ops`.
- Dependencies:
  - DesignWare host init/setup/wait-for-link.
  - DT PHY, all enabled clocks, and regulator bulk APIs.
  - ELBI MMIO base supplied by the generic DWC parser/resources.
- Integration role:
  - `exynos_pcie_host_init()` resets the core, powers on the PHY, deasserts reset, and enables pulse interrupts before generic RC setup proceeds.
  - Suspend/resume noirq fully powers down/up regulators and PHY, then rebuilds RC state with `dw_pcie_setup_rc()` and restarts LTSSM.
- Risks:
  - Error handling in `exynos_pcie_host_init()` ignores return values from `phy_init()`/`phy_power_on()`.
  - Resume path ignores `exynos_pcie_host_init(pp)` return value and assumes it succeeds.
  - IRQ handling only clears latched pulse bits; it does not demultiplex downstream INTx/MSI itself.
- Study notes: main platform distinction is DBI sideband gating and that the bridge’s own config space is served by custom `pci_ops`, not the default DWC accessor path.
