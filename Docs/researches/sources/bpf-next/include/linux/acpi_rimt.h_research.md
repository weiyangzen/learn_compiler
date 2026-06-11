# Research: sources/bpf-next/include/linux/acpi_rimt.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/linux/acpi_rimt.h`
- Purpose: hook points for ACPI RIMT-based IOMMU registration and ID configuration.
- Important symbols/configuration: `rimt_iommu_register()` requires `CONFIG_ACPI_RIMT`; `rimt_iommu_configure_id()` additionally requires `CONFIG_IOMMU_API`.
- Dependencies/integration: device/IOMMU plumbing only; everything else is hidden.
- Risks: two-layer config gating means registration and per-device configuration can be independently unavailable.
- Study notes: the surface is intentionally tiny, indicating RIMT parsing/ownership is centralized elsewhere.
