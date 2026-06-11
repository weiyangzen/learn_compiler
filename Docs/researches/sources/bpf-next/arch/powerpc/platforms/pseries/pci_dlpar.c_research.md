# Research: sources/bpf-next/arch/powerpc/platforms/pseries/pci_dlpar.c

Source group: `group-000851-ee88c56dfae8`
Grouped report: `Docs/researches/groups/group-000851-ee88c56dfae8_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/pci_dlpar.c`
- Purpose: dynamic PHB add/remove support for PCI hotplug/DLPAR on pSeries.
- Key symbols/config: `init_phb_dynamic()` registers NUMA nodes if needed, allocates a `pci_controller`, sets up RTAS/OF ranges/MSI/IOMMU/EEH, scans the PHB, and finishes bus addition; `remove_phb_dynamic()` tears that back down after ensuring the root bus has no children/devices.
- Dependencies/integration/risk: integrates with EEH, MSI domain management, IOMMU registration, deferred host-bridge release, and the root-bridge prepare callback in `pci.c/setup.c`. Main constraints are strict emptiness requirements on removal and reliance on deferred freeing through `pcibios_free_controller_deferred()`.
