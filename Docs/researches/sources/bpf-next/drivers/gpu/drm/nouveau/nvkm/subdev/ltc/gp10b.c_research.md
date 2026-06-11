# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/ltc/gp10b.c

Source group: `group-001752-9f26a4227bd3`
Grouped report: `Docs/researches/groups/group-001752-9f26a4227bd3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/ltc/gp10b.c`
Purpose/role: Tegra GP10B LTC backend with custom init to publish LTC count and optional IOMMU stream ID. Important symbols: `gp10b_ltc_init()`, `gp10b_ltc` table, `gp10b_ltc_new()`. Dependencies: `tegra_dev_iommu_get_stream_id()` plus inherited GP100/GM107/GF100 helpers. Risks/study notes: init behavior is SoC-specific; note the somewhat unusual truthiness check around `tegra_dev_iommu_get_stream_id()` before writing SID.
