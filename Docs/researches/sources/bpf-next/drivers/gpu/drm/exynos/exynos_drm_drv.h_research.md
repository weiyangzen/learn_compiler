# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_drv.h

Source group: `group-001639-a26d435c5694`
Grouped report: `Docs/researches/groups/group-001639-a26d435c5694_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_drv.h`
- Shared internal header for Exynos DRM core types: defines output types, plane state/config/capabilities, CRTC callback ABI, private per-file/per-device data, and compile-time stubs for optional modules like DPI and FIMC checks.
- Core symbols are `enum exynos_drm_output_type`, `struct exynos_drm_plane_state`, `struct exynos_drm_plane`, `struct exynos_drm_crtc_ops`, `struct exynos_drm_crtc`, `struct exynos_drm_private`, and helpers like `to_exynos_crtc()` and `is_drm_iommu_supported()`.
- Study notes: this is the main integration contract for the subset; backends populate `ctx`, optional `pipe_clk`, and CRTC ops, while other modules consume `MAX_FB_BUFFER`, DMA helpers, and the exported platform-driver externs.
