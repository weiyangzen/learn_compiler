# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_fb.c

Source group: `group-001639-a26d435c5694`
Grouped report: `Docs/researches/groups/group-001639-a26d435c5694_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_fb.c`
- Framebuffer and mode-config setup for Exynos DRM: validates framebuffer GEM backing, creates DRM framebuffer objects from GEM planes, exposes DMA-address lookup for scanout code, and installs atomic mode-config callbacks.
- Important symbols are `check_fb_gem_memory_type()`, `exynos_drm_framebuffer_init()`, `exynos_user_fb_create()`, `exynos_drm_fb_dma_addr()`, and `exynos_drm_mode_config_init()`; framebuffer creation depends on `exynos_drm_gem_get()` and `drm_helper_mode_fill_fb_struct()`.
- Risks/study notes: noncontiguous GEM buffers are rejected only when no IOMMU mapping exists; user-FB size checks are per-plane and based on `height * pitch + offset`; study this together with `exynos_drm_gem.c` and scanout drivers that consume `exynos_drm_fb_dma_addr()`.
