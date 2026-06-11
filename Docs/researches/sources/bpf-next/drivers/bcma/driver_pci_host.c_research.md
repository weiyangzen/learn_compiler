# Research: sources/bpf-next/drivers/bcma/driver_pci_host.c

Source group: `group-001059-fbe6b016ecc4`
Grouped report: `Docs/researches/groups/group-001059-fbe6b016ecc4_research.md`

## `sources/bpf-next/drivers/bcma/driver_pci_host.c`
Purpose: BCMA PCI core support when the core is acting as a PCIe root complex/host bridge on SoCs.

Important symbols/configuration: `bcma_core_pci_is_in_hostmode` probes host mode on specific chip families; `bcma_extpci_{read,write}_config` implement config-space access for internal bridge device 0 and external downstream devices; `bcma_core_pci_hostmode_init` sets windows/resources, resets RC, enables CRS, configures payload/read request sizes, and registers a MIPS PCI controller. PCI fixups and exported platform hooks are `bcma_core_pci_fixup_*`, `bcma_core_pci_plat_dev_init`, `bcma_core_pci_pcibios_map_irq`.

Dependencies/integration: uses Linux PCI core, MIPS-specific `get_dbe` bus probing, `ioremap`/`iounmap`, `register_pci_controller`, and BCMA chip IDs/resource constants. `driver_pci.c` dispatches here when `hostmode` is true.

Risks: strongly architecture-specific despite generic-looking interfaces; external config accesses transiently `ioremap` a word-sized MMIO window per transaction; capability walking reads `PCI_STATUS` as `u8`, which is unusual and worth checking carefully; chip-specific window setup branches are easy to regress.

Study notes: device 0 is the local bridge with special direct/indirect paths; devices `>=1` use translated config windows. The CRS path is notable because it actively polls vendor IDs after reset.
