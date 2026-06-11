# Research: sources/bpf-next/arch/s390/pci/pci_iov.h

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/s390/pci/pci_iov.h`
Header for optional SR-IOV zPCI hooks. It declares VF setup/removal/resource helpers and provides no-op stubs under `!CONFIG_PCI_IOV`; dependency is only generic PCI typing. Integration role is compile-time feature gating with minimal caller branching.
