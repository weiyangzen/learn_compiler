# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_pci_sriov.c

Source group: `group-001841-cce9faf8664b`
Grouped report: `Docs/researches/groups/group-001841-cce9faf8664b_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pci_sriov.c`
- Purpose: PF-side SR-IOV enable/disable orchestration for Xe VFs.
- Important symbols: `xe_pci_sriov_configure()`, `pf_enable_vfs()`, `pf_disable_vfs()`, `pf_link_vfs()`, `resize_vf_vram_bar()`, `xe_pci_sriov_get_vf_pdev()`.
- Dependencies/integration: coordinates PCI SR-IOV core, Xe SR-IOV provisioning/control/sysfs helpers, GuC engine activity accounting, runtime PM pinning, VF reset, and PF/VF device links for resume ordering.
- Risks/study notes: PF keeps an extra runtime PM ref while VFs exist because VFs lack PM capability. Error unwinding must undo provisioning and PM state. VF LMEM BAR size may be adjusted only on dGPU.
