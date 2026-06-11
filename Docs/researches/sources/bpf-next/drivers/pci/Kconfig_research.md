# Research: sources/bpf-next/drivers/pci/Kconfig

Source group: `group-002945-36ecce55c0bb`
Grouped report: `Docs/researches/groups/group-002945-36ecce55c0bb_research.md`

## `sources/bpf-next/drivers/pci/Kconfig`
- Purpose: top-level PCI core configuration menu. It gates generic PCI support, core subsystems, optional features, and pulls in PCIe/hotplug/controller/endpoint submenus.
- Important configuration: `PCI`, `PCI_MSI`, `PCI_QUIRKS`, `PCI_IOV`, `PCI_PRI`, `PCI_PASID`, `PCI_P2PDMA`, `PCI_DOE`, `PCI_TSM`, `PCI_DYNAMIC_OF_NODES`, `VGA_ARB`, and the expert choice controlling compile-time PCIe bus tuning (`PCIE_BUS_*`).
- Dependencies/integration: many options select core helpers (`GENERIC_MSI_IRQ`, `IRQ_MSI_LIB`, `OF_DYNAMIC`, `NLS`) or depend on architecture/runtime facilities (`MMU`, `ZONE_DEVICE`, `LEDS_CLASS`, `OF_IRQ`, `XEN_PV`, `HYPERV_VMBUS`).
- Risks/study notes: config relationships are policy-bearing. `PCI_ATS` is auto-selected by several features, `PCI_MSI` is broadly assumed by controller drivers, and the bus-tuning choice can be overridden at boot with `pci=` parameters.
