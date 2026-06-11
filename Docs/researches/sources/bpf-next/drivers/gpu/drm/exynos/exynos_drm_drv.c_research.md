# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_drv.c

Source group: `group-001639-a26d435c5694`
Grouped report: `Docs/researches/groups/group-001639-a26d435c5694_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_drv.c`
- Top-level Exynos DRM driver: defines the `drm_driver`, per-file open/close behavior, Exynos-specific IOCTL table, component-master bind/unbind, PM hooks, and registration order for all Exynos display/IPP/G2D platform drivers and virtual devices.
- Important symbols/config are `exynos_drm_driver`, `exynos_drm_drivers[]`, `DRM_COMPONENT_DRIVER`/`DRM_VIRTUAL_DEVICE`/`DRM_FIMC_DEVICE`, `exynos_drm_bind()`, and `exynos_drm_match_add()`; integration spans GEM, fbdev emulation, G2D, IPP, VIDI, and all component subdrivers.
- Risks/study notes: possible-clone setup runs before `component_bind_all()`, so only already-present encoders are included; component matching relies on platform driver discovery order; follow the unwind labels in `exynos_drm_bind()` to understand ownership of DMA mappings, mode_config, and `dev_private`.
