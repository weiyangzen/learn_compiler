# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_g2d.h

Source group: `group-001639-a26d435c5694`
Grouped report: `Docs/researches/groups/group-001639-a26d435c5694_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_g2d.h`
- Public internal header for optional G2D support: exposes IOCTL handlers and per-file open/close hooks when `CONFIG_DRM_EXYNOS_G2D` is enabled.
- When G2D is disabled, all IOCTLs return `-ENODEV` while `g2d_open()`/`g2d_close()` become harmless stubs, allowing the main DRM driver to compile unconditionally against them.
- Study notes: the header is mainly ABI glue for `exynos_drm_drv.c` open/postclose and IOCTL table wiring.
