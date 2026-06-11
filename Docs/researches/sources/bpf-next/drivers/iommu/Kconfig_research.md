# Research: sources/bpf-next/drivers/iommu/Kconfig

Source group: `group-002045-fa7e24f9b43d`
Grouped report: `Docs/researches/groups/group-002045-fa7e24f9b43d_research.md`

## `sources/bpf-next/drivers/iommu/Kconfig`
- Purpose: top-level IOMMU configuration surface for generic pagetable helpers, core APIs, policy defaults, and many vendor drivers.
- Important symbols/configuration: `IOMMU_SUPPORT` gates the whole subsystem; `IOMMU_API`, `IOMMU_DMA`, `OF_IOMMU`, `IOMMU_SVA`, `IOMMU_IOPF`, and the `IOMMU default domain type` choice define shared behavior; generic pagetable options include `IOMMU_IO_PGTABLE_*`; many vendor drivers are declared here, including `MSM_IOMMU`, `EXYNOS_IOMMU`, `AMD_IOMMU`, `APPLE_DART`, `VIRTIO_IOMMU`, etc.
- Dependencies: architecture and feature predicates drive availability; several entries `select` shared core pieces like `IOMMU_API`, `IOMMU_IOVA`, `ARM_DMA_USE_IOMMU`, `IOMMU_IO_PGTABLE_*`.
- Integration role: this file is the subsystem policy hub. It controls whether shared code in `drivers/iommu/Makefile` is compiled and which vendor backends exist.
- Risks: many options force-select shared capabilities, so enabling a vendor driver can pull in substantial subsystem behavior. The default-domain choice materially changes runtime isolation/performance semantics.
- Study notes: read this in two passes: first the generic core/domain settings, then vendor-specific enablement blocks.
