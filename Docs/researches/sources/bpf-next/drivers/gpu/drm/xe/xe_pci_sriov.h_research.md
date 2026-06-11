# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_pci_sriov.h

Source group: `group-001841-cce9faf8664b`
Grouped report: `Docs/researches/groups/group-001841-cce9faf8664b_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pci_sriov.h`
- Purpose: SR-IOV callback declarations with `CONFIG_PCI_IOV` stubs.
- Important symbols: `xe_pci_sriov_configure()`, `xe_pci_sriov_get_vf_pdev()`.
- Dependencies/integration: used by PCI driver registration and PF helper code.
- Risks/study notes: when SR-IOV is disabled in config, configure becomes a no-op stub returning `0`, so callers must already be conditioned on platform/support.
