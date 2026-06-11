# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_pci.h

Source group: `group-001841-cce9faf8664b`
Grouped report: `Docs/researches/groups/group-001841-cce9faf8664b_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pci.h`
- Purpose: small PCI driver public header.
- Important symbols: `xe_register_pci_driver()`, `xe_unregister_pci_driver()`, `xe_pci_to_pf_device()`.
- Dependencies/integration: used by module init/exit and VF-to-PF lookup paths.
- Risks/study notes: header assumes `struct xe_device` is visible from includers even though only `pci_dev` is forward declared here.
