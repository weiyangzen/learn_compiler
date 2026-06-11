# Research: sources/bpf-next/include/linux/pci-ide.h

Source group: `group-003795-c6a786e4fa55`
Grouped report: `Docs/researches/groups/group-003795-c6a786e4fa55_research.md`

## `sources/bpf-next/include/linux/pci-ide.h`
Purpose: common helpers and data structures for PCIe IDE key-management / selective stream setup. Important symbols are `enum pci_ide_partner_select`, `struct pci_ide_partner`, `struct pci_ide_regs`, `struct pci_ide`, `PCI_IDE_RESERVED_STREAM_ID`, and stream lifecycle helpers (`pci_ide_stream_alloc/setup/enable/...`). Dependencies are PCI host bridge/device types and bus-region descriptions; integration role is mid-layer coordination for IDE-capable devices, root ports, and host bridge stream pools. Risks/study notes: the API models multi-party state (endpoint, root port, host bridge), so partner slot semantics and stream ID ownership are the key study area.
