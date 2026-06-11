# Research: sources/bpf-next/arch/s390/include/asm/pci.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/pci.h`
Top-level zPCI architecture header. It defines bus/device minima, core `struct zpci_bus` and `struct zpci_dev`, function measurement block formats, resource/BAR/MMIO state, DMA/IOMMU/MSI/hotplug hooks, sysfs groups, and many lifecycle APIs for enable/disable/scan/reset/query. Integration spans CLP firmware queries, PCI core, IOMMU, KVM passthrough, MSI domains, and debugfs; risks include large mutable device state under multiple locks (`state_lock`, `dom_lock`, `kzdev_lock`, `fmb_lock`) and the fact that zPCI semantics differ substantially from generic PCI assumptions.
