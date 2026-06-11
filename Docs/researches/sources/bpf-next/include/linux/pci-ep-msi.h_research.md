# Research: sources/bpf-next/include/linux/pci-ep-msi.h

Source group: `group-003795-c6a786e4fa55`
Grouped report: `Docs/researches/groups/group-003795-c6a786e4fa55_research.md`

## `sources/bpf-next/include/linux/pci-ep-msi.h`
Purpose: endpoint-function-side doorbell/MSI allocation API. Important symbols are `pci_epf_alloc_doorbell()` and `pci_epf_free_doorbell()`, gated by `CONFIG_PCI_ENDPOINT_MSI_DOORBELL`. Dependency is just forward-declared `struct pci_epf`; integration role is a small extension for EPF drivers needing RC-provisioned MSI doorbells. Risks/study notes: disabled-config fallback returns `-ENODATA`, so EPF drivers should treat this as optional capability.
