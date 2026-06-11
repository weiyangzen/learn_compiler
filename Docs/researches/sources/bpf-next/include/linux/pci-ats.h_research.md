# Research: sources/bpf-next/include/linux/pci-ats.h

Source group: `group-003795-c6a786e4fa55`
Grouped report: `Docs/researches/groups/group-003795-c6a786e4fa55_research.md`

## `sources/bpf-next/include/linux/pci-ats.h`
Purpose: feature-gated API for PCI ATS, PRI, and PASID capabilities. Important symbols are `pci_enable_ats()`, `pci_prepare_ats()`, `pci_enable_pri()`, `pci_enable_pasid()`, related query helpers, and stubbed fallbacks returning `-ENODEV`/`-EINVAL` when configs are disabled. Dependency is `pci.h`; integration role is capability management used by IOMMU/SVA or advanced DMA subsystems. Risks/study notes: callers must handle configuration-disabled stubs and capability absence uniformly, and some helpers return booleans while others return errno-style integers.
