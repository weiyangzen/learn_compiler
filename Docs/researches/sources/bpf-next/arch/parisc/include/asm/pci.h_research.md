# Research: sources/bpf-next/arch/parisc/include/asm/pci.h

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/include/asm/pci.h`
Host-bridge and PCI-core interface for PA: defines `pci_hba_data`, PA port-space encoding, `pci_port_ops`, `pci_bios_ops`, and renumbering/resource policies. It is central to PA PCI enumeration and IOMMU integration; risks are sparse bus numbering assumptions and the documented weak/slow characteristics of PIO versus MMIO.
