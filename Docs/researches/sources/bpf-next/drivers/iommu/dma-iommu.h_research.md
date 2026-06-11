# Research: sources/bpf-next/drivers/iommu/dma-iommu.h

Source group: `group-002048-eb3061fdec5d`
Grouped report: `Docs/researches/groups/group-002048-eb3061fdec5d_research.md`

## `sources/bpf-next/drivers/iommu/dma-iommu.h`
- Purpose: small internal header exposing the dma-iommu service surface and disabled-feature stubs.
- Important symbols/config: `iommu_setup_dma_ops()`, DMA/MSI cookie management, `iommu_dma_init_fq()`, `iommu_dma_get_resv_regions()`, `iommu_dma_sw_msi()`, and `iommu_dma_forcedac`.
- Dependencies: only `linux/iommu.h` at the header level; actual functionality is conditional on `CONFIG_IOMMU_DMA`.
- Integration role: shared by IOMMU drivers that need DMA-domain wiring or generic reserved-region/MSI helpers.
- Risks: when `CONFIG_IOMMU_DMA` is off, helpers compile to stubs returning `-EINVAL`/`-ENODEV` or doing nothing, so callers must be written to tolerate absence.
- Study notes: this file is interface-only; all operational detail is in `dma-iommu.c`.
