# Research: sources/bpf-next/drivers/bcma/driver_pci.c

Source group: `group-001059-fbe6b016ecc4`
Grouped report: `Docs/researches/groups/group-001059-fbe6b016ecc4_research.md`

## `sources/bpf-next/drivers/bcma/driver_pci.c`
Purpose: core PCIe helper/bring-up code for BCMA PCI cores in client or host context, plus MDIO-based SERDES access and low-power tweaks.

Important symbols/configuration: `bcma_pcie_read`/`bcma_pcie_write` do indirect PCIe register access; `bcma_pcie_mdio_{read,write,set_phy,writeread}` drive SERDES MDIO with revision split at `core->id.rev >= 10`; `bcma_core_pci_early_init`, `bcma_core_pci_init`, `bcma_core_pci_power_save`, `bcma_core_pci_{up,down}` are the public lifecycle hooks.

Dependencies/integration: depends on `pcicore_read*/write*`, `bcma_core_pci_is_in_hostmode`, and many `BCMA_CORE_PCI_*` register definitions from headers; `main.c` wires this into bus registration, and `host_pci.c` calls the exported runtime helpers.

Risks: revision-specific magic values and polling loops have no hard failure reporting; MDIO timeouts silently return partial/default values; `setup_done` is checked but never set in this file, so completion state must be handled elsewhere.

Study notes: the file is split into R/W ops, early init, workarounds, init, and runtime power management; host mode exits early from some client-side fixups.
