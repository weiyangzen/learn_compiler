# Research: sources/bpf-next/drivers/pci/controller/pcie-rcar-host.c

Source group: `group-002952-23ac3cb66154`
Grouped report: `Docs/researches/groups/group-002952-23ac3cb66154_research.md`

## `sources/bpf-next/drivers/pci/controller/pcie-rcar-host.c`
- Purpose: Renesas R-Car PCIe root-complex driver with custom config access, MSI domain management, outbound/inbound address translation setup, PHY-family-specific initialization, link speed changes, and power-management resume handling.
- Important symbols/configuration: `struct rcar_pcie_host` embeds shared `struct rcar_pcie`, optional PHY, bus clock, MSI state, and a SoC-specific PHY init callback. `rcar_pcie_config_access()` is the core config-space engine, including the special case that binds RC self-config to device 0 on the root bus. MSI handling is built around `struct rcar_msi`, `rcar_msi_domain_ops`, and `msi_create_parent_irq_domain()`.
- Dependencies: Shared `pcie-rcar` helpers, irqdomain/MSI core, regulators, runtime PM, optional generic PHY or hardcoded PHY register sequences depending on SoC match.
- Integration role: Probe enables supplies/runtime PM/resources, initializes PHY/hardware, optionally enables MSI, then registers the PCI host bridge. Resume code reprograms inbound DMA windows and MSI target state.
- Risks: ARM-only `*_workaround()` assembly exists because config accesses can fault asynchronously; this indicates hardware fragility around config transactions. `rcar_pcie_resume()` logs link-up after only re-running PHY init and inbound mapping, without obviously re-running full `rcar_pcie_hw_init()`, so suspend/resume semantics rely on retained controller state. `LIST_HEAD(res);` in `rcar_pcie_hw_enable()` is unused.
- Study notes: The file has three separable concerns: config access, PHY init, and MSI. Understanding `rcar_pcie_config_access()` and `rcar_pcie_hw_init()` gives most of the RC behavior.
