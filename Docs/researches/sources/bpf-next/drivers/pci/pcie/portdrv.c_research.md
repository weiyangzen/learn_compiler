# Research: sources/bpf-next/drivers/pci/pcie/portdrv.c

Source group: `group-002961-cdb622a6eb5f`
Grouped report: `Docs/researches/groups/group-002961-cdb622a6eb5f_research.md`

## `sources/bpf-next/drivers/pci/pcie/portdrv.c`
- Central PCIe Port Bus driver. It discovers which native services a port can host, allocates IRQ vectors, creates one child `struct pcie_device` per service, dispatches PM callbacks to service drivers, and registers the top-level `pcieport` PCI driver.
- Key symbols: `get_port_device_capability()`, `pcie_init_service_irqs()`, `pcie_port_device_register()`, `pcie_port_find_device()`, and service registration helpers `pcie_port_service_register()/unregister()`. Boot flags are `pcie_ports=compat|native|dpc-native`.
- Dependencies/integration: glues together PME/AER/DPC/BWCTRL/HP service drivers, uses interrupt message numbers from PCIe/AER/DPC capabilities, and manages shared MSI/MSI-X vectors where the spec allows.
- Risk/study notes: service availability depends on both device capability bits and platform ownership (`native_*` flags/_OSC results). Shared-vector assignment means PME, hotplug, and bandwidth notification are intentionally multiplexed.
