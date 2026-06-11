# Research: sources/bpf-next/drivers/gpu/drm/tegra/fbdev.c

Source group: `group-001810-e5088fdec427`
Grouped report: `Docs/researches/groups/group-001810-e5088fdec427_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/fbdev.c`
- Purpose: fbdev emulation glue on top of Tegra DRM, including mmap support and fbdev framebuffer allocation.
- Important symbols: `tegra_fb_mmap()`, `tegra_fbdev_fb_destroy()`, `tegra_fbdev_driver_fbdev_probe()`, `tegra_fb_ops`.
- Dependencies/integration: uses `drm_fb_helper`, Tegra GEM mmap path (`__tegra_gem_mmap()`), `tegra_bo_create()`, `tegra_fb_alloc()`, and legacy fbdev `fb_info` fields such as `screen_buffer` and `fix.smem_start`.
- Risks/study notes: probe does a special `vmap()` only when `bo->pages` exists, matching IOMMU-backed BOs; cleanup must mirror that mapping. The destroy path assumes plane 0 backing storage semantics from Tegra BOs.
