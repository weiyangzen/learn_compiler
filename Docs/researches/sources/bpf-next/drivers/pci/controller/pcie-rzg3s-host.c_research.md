# Research: sources/bpf-next/drivers/pci/controller/pcie-rzg3s-host.c

Source group: `group-002952-23ac3cb66154`
Grouped report: `Docs/researches/groups/group-002952-23ac3cb66154_research.md`

## `sources/bpf-next/drivers/pci/controller/pcie-rzg3s-host.c`
- Purpose: Renesas RZ/G3S/RZ/G3E PCIe root-complex driver with split root/child config ops, SoC-specific reset/SYSC/PHY handling, inbound/outbound window programming, INTx+MSI domains, runtime PM, and suspend/resume recovery.
- Important symbols/configuration: `struct rzg3s_pcie_host` holds AXI/PCIe bases, reset groups, SYSC descriptor, IRQ domains, MSI state, per-port refclk/vendor/device IDs, and a raw spinlock for shared hardware access. `struct rzg3s_pcie_soc_data` parameterizes PHY init, reset naming, and SYSC bit locations. Child config cycles are explicit AXI requests via `RZG3S_PCI_REQ*`; root config uses `map_bus` on `host->pcie`.
- Dependencies: PCI host bridge core with separate `ops` and `child_ops`, runtime PM, reset bulk APIs, syscon/regmap, irqdomain/MSI library, DT properties for port IDs and `max-link-speed`.
- Integration role: Probe puts the controller in RC mode via SYSC, deasserts power resets, enables runtime PM clocks, programs DMA/resource windows, initializes IRQ domains, configures hardware/link, then exposes root and child config accessors to PCI core.
- Risks: Child subword config writes use RMW and explicitly warn about possible adjacent RW1C corruption. MSI setup depends on finding a DMA-mapped window inside an already-enabled AXI inbound window; failure there aborts MSI support. Cleanup logic around `config_pre_init`/`config_deinit` is subtle and SoC-dependent. This file contains 2025-era code and newer APIs (`guard`, `scoped_guard`, `field_prep`), so backporting risk is high.
- Study notes: The SoC abstraction is meaningful here; RZ/G3S and RZ/G3E differ substantially in reset and SYSC programming even though the rest of the host logic is shared.
