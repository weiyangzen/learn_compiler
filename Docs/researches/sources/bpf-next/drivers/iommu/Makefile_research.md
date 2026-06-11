# Research: sources/bpf-next/drivers/iommu/Makefile

Source group: `group-002045-fa7e24f9b43d`
Grouped report: `Docs/researches/groups/group-002045-fa7e24f9b43d_research.md`

## `sources/bpf-next/drivers/iommu/Makefile`
- Purpose: build manifest for generic IOMMU code and vendor backends.
- Important symbols/configuration: always-descended directories `arm/ iommufd/`; generic objects like `iommu.o`, `iommu-pages.o`, `iommu-traces.o`, `dma-iommu.o`, `io-pgtable*.o`, `of_iommu.o`; vendor objects wired to matching Kconfig symbols such as `msm_iommu.o`, `exynos-iommu.o`, `apple-dart.o`; `CONFIG_GENERIC_PT` pulls `generic_pt/fmt/`.
- Dependencies: direct mapping from Kconfig symbols to objects/subdirs.
- Integration role: ties Kconfig selections to actual compilation units and ensures the core is built before backend drivers depend on it.
- Risks: ordering is mostly conventional, but incorrect symbol expectations can make a feature appear “configured” while its object is absent.
- Study notes: useful as an index of subsystem scope and where vendor implementations live.
