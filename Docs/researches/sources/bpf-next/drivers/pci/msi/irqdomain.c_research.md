# Research: sources/bpf-next/drivers/pci/msi/irqdomain.c

Source group: `group-002958-781c097560c8`
Grouped report: `Docs/researches/groups/group-002958-781c097560c8_research.md`

## `sources/bpf-next/drivers/pci/msi/irqdomain.c`
- Purpose: PCI MSI/MSI-X irqdomain integration. It decides hierarchy-vs-legacy setup paths, defines per-device MSI and MSI-X irqdomain templates/chip ops, creates/removes per-device domains, checks domain feature support, and maps requester IDs through OF/IORT alias logic.
- Important symbols/config: `pci_msi_template` vs `pci_msix_template` encode feature flags; `pci_setup_msi_device_domain()` and `_msix_...()` are mutually exclusive; `pci_msi_domain_supports()` treats parent-domain flags as authoritative for hierarchical domains.
- Dependencies/integration/risk: depends on generic MSI core, irqdomain, OF/IORT firmware mapping, DMA alias walking. Risk is feature gating mismatch between legacy and hierarchical paths, plus requester-ID alias assumptions for remapping hardware.
