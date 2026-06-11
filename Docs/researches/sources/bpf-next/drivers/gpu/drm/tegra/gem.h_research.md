# Research: sources/bpf-next/drivers/gpu/drm/tegra/gem.h

Source group: `group-001810-e5088fdec427`
Grouped report: `Docs/researches/groups/group-001810-e5088fdec427_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/gem.h`
- Purpose: public Tegra GEM/BO type definitions and API declarations.
- Important symbols: `struct tegra_bo`, tiling enums `TEGRA_BO_TILING_MODE_*`, sector-layout enums, `TEGRA_BO_BOTTOM_UP`, conversion helpers `to_tegra_bo()` / `host1x_to_tegra_bo()`.
- Dependencies/integration: documents the four storage/mapping modes in a useful table: allocated/imported crossed with DMA API/IOMMU API. Other subsystems rely on `iova`, `pages`, `sgt`, `dma_buf`, and tiling fields.
- Risks/study notes: `tegra_bo.size` is explicitly the IOMMU-mapped size, not always equal to `gem.size`; callers need to distinguish those. The header makes the BO dual-role explicit: DRM GEM object plus host1x BO.
