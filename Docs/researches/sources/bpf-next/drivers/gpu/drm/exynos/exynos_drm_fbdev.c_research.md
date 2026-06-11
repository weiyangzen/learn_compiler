# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_fbdev.c

Source group: `group-001639-a26d435c5694`
Grouped report: `Docs/researches/groups/group-001639-a26d435c5694_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_fbdev.c`
- fbdev emulation support: allocates a write-combined GEM buffer, wraps it in a DRM framebuffer, fills `fb_info`, exposes `mmap` via PRIME helpers, and supplies `fb_destroy` cleanup for the fb-helper client.
- Key symbols are `exynos_drm_fb_ops`, `exynos_drm_fbdev_driver_fbdev_probe()`, and `exynos_drm_fbdev_update()`; integration depends on `exynos_drm_framebuffer_init()` and `exynos_drm_gem_create()` with `EXYNOS_BO_WC`.
- Risks/study notes: visible size bookkeeping uses `width * height * cpp[0]` rather than pitch-based allocation length; `screen_buffer` points at `exynos_gem->kvaddr + offset`, so this path requires kernel mapping; pair with `exynos_drm_fbdev.h` for the compile-time hook into `drm_driver`.
