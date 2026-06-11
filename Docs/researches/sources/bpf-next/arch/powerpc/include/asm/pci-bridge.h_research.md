# Research: sources/bpf-next/arch/powerpc/include/asm/pci-bridge.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/pci-bridge.h`
- Purpose: PowerPC host-bridge abstraction for PCI.
- Important symbols/config: `struct pci_controller_ops`, `struct pci_controller`, early config-space accessors, indirect-config helpers, OF/device-node association, and PPC64-only `struct pci_dn`.
- Dependencies/integration: central to PCI host bridge discovery, config access, MSI/IOMMU integration, EEH, SR-IOV metadata, and OF-driven PCI topology.
- Risks/study notes: `pci_controller` mixes generic bridge resources with platform quirks (`indirect_type` flags) and PPC64-only metadata; this is a high-fanout integration header.
