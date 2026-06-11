# Research: sources/bpf-next/drivers/iommu/amd/Makefile

Source group: `group-002045-fa7e24f9b43d`
Grouped report: `Docs/researches/groups/group-002045-fa7e24f9b43d_research.md`

## `sources/bpf-next/drivers/iommu/amd/Makefile`
- Purpose: build rules for AMD IOMMU sources.
- Important symbols/configuration: base driver always includes `iommu.o init.o quirks.o ppr.o pasid.o`; optional `iommufd.o nested.o` under `CONFIG_AMD_IOMMU_IOMMUFD`; optional `debugfs.o` under `CONFIG_AMD_IOMMU_DEBUGFS`.
- Dependencies: driven by AMD-specific Kconfig symbols.
- Integration role: shows the AMD driver is split between core runtime, init path, PPR/PASID handling, optional nested/IOMMUFD support, and debug instrumentation.
- Risks: none in isolation, but it reveals that `init.c` is only one slice of the implementation.
- Study notes: useful when mapping declarations in headers to likely implementation files.
