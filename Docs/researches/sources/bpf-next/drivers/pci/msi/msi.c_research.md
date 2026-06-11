# Research: sources/bpf-next/drivers/pci/msi/msi.c

Source group: `group-002958-781c097560c8`
Grouped report: `Docs/researches/groups/group-002958-781c097560c8_research.md`

## `sources/bpf-next/drivers/pci/msi/msi.c`
- Purpose: core PCI MSI/MSI-X state machine. It validates MSI availability, sets up managed context, creates MSI descriptors, programs MSI/MSI-X messages/table entries, enables/disables/restores modes, maps/unmaps MSI-X tables, and exposes low-level helpers like `pci_write_msi_msg()`.
- Important symbols/config: global `pci_msi_enable`; `pci_msi_supported()` walks parent buses for `PCI_BUS_FLAGS_NO_MSI`; `msi_capability_init()` and `msix_capability_init()` are the main hardware programming paths; `pcim_setup_msi_release()` adds implicit devres cleanup for managed devices.
- Dependencies/integration/risk: central dependency for public MSI APIs, irqdomain setup, arch hooks, MMIO table access, and sysfs MSI descriptor publication. Risk areas are mode exclusivity (MSI vs MSI-X), descriptor lifetime/locking, broken-device quirks (`PCI_DEV_FLAGS_*`), and complicated managed-resource side effects noted in comments.
