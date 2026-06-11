# Research: sources/bpf-next/arch/alpha/kernel/pci_impl.h

Source group: `group-000678-a82547cd5dbd`
Grouped report: `Docs/researches/groups/group-000678-a82547cd5dbd_research.md`

## `sources/bpf-next/arch/alpha/kernel/pci_impl.h`
Purpose: shared Alpha PCI internals header for address-space defaults, hose/IOMMU declarations, and SRM-restore feature gating.
Important symbols: default IO/mem base macros, `COMMON_TABLE_LOOKUP`, `struct pci_iommu_arena`, `ALPHA_RESTORE_SRM_SETUP` logic, hose globals, IOMMU API declarations.
Dependencies/integration: included by PCI and process/shutdown code; captures platform-level assumptions about sparse windows and ISA/bridge behavior.
Risks/study notes: many constants are policy, not just definition; comments explain historical hardware hazards that shape allocation strategy.
