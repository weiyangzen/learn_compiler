# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_platform.c

Source group: `group-001735-97a72d979e54`
Grouped report: `Docs/researches/groups/group-001735-97a72d979e54_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_platform.c`
Platform-driver wrapper for Tegra-based Nouveau devices. `nouveau_platform_probe()` fetches `nvkm_device_tegra_func` match data and delegates to `nouveau_platform_device_create()`, while suspend/resume forward to `gk20a_devfreq_*` when PM sleep is enabled.

Dependencies include OF match tables and Tegra devfreq support. Integration role: platform analogue to PCI probe/remove, with SoC-specific match data such as `iommu_bit`, `require_vdd`, and `require_ref_clk`.

Study note: most heavy lifting still lives in shared DRM init paths; this file mainly binds firmware/DT configuration to that common core.
