# Research: sources/bpf-next/drivers/iommu/amd/Kconfig

Source group: `group-002045-fa7e24f9b43d`
Grouped report: `Docs/researches/groups/group-002045-fa7e24f9b43d_research.md`

## `sources/bpf-next/drivers/iommu/amd/Kconfig`
- Purpose: AMD IOMMU-specific configuration knobs.
- Important symbols/configuration: `AMD_IOMMU` is a bool on `X86_64 && PCI && ACPI && HAVE_CMPXCHG_DOUBLE`, and selects a large dependency set including `IOMMU_API`, `IOMMU_IOVA`, `IOMMU_SVA`, `IOMMU_IOPF`, `GENERIC_PT`, and AMD/x86 pagetable formats; `AMD_IOMMU_IOMMUFD` enables experimental IOMMUFD features; `AMD_IOMMU_DEBUGFS` exposes internal state via DebugFS with strong warnings.
- Dependencies: tightly coupled to x86/ACPI PCI systems and advanced kernel features like PASID/PRI/ATS plumbing.
- Integration role: defines the feature envelope that the AMD sources rely on, including optional nested/IOMMUFD and debug support.
- Risks: the driver is not modular here; it is a built-in bool with a broad `select` footprint. DebugFS is explicitly non-production.
- Study notes: the `select IOMMU_PT_*` lines show the AMD driver’s dependency on the newer generic pagetable infrastructure.
