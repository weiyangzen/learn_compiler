# Research: sources/bpf-next/include/xen/interface/io/pciif.h

Source group: `group-003891-62dcb2fb1865`
Grouped report: `Docs/researches/groups/group-003891-62dcb2fb1865_research.md`

## `sources/bpf-next/include/xen/interface/io/pciif.h`
Purpose: common shared-page ABI for PCI frontend/backend operations including config-space access, MSI/MSI-X control, and AER handling. Important symbols are `XEN_PCI_MAGIC`, `XEN_PCIF_*`/`XEN_PCIB_*` flags, `XEN_PCI_OP_*`, `XEN_PCI_ERR_*`, `SH_INFO_MAX_VEC`, `struct xen_pci_op`, `struct xen_pcie_aer_op`, and `struct xen_pci_sharedinfo`; integration role is coordination for PCI passthrough/backend services. Risks/study notes: the magic/version string must change when the file changes, `SH_INFO_MAX_VEC` is page-size constrained, and lack of explicit packing means native layout assumptions are part of the ABI contract.
