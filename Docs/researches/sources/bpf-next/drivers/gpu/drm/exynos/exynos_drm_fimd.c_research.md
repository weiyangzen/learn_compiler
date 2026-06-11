# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_fimd.c

Source group: `group-001639-a26d435c5694`
Grouped report: `Docs/researches/groups/group-001639-a26d435c5694_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_fimd.c`
- Main LCD controller backend for Exynos DRM: creates planes/CRTC, computes pixel-clock divisors, programs timing and window registers, handles vblank/TE/triggering for RGB and i80 command modes, and optionally binds a DPI encoder.
- Important symbols are `struct fimd_driver_data`, `struct fimd_context`, `fimd_crtc_ops`, `fimd_commit()`, `fimd_update_plane()`, `fimd_atomic_enable/disable()`, and per-window format/capability tables; DT match data selects SoC register layout quirks like shadow registers, `VIDOUT_CON`, DP clock, and hardware triggering.
- Risks/study notes: `fimd_bind()` ignores the return value of `exynos_dpi_bind()`; plane updates depend on shadow-protect sequencing around atomic begin/flush; read together with `exynos_drm_crtc.c`, `exynos_drm_plane` code, and `exynos_drm_dpi.c` for full display-pipeline setup.
