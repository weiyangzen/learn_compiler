# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/omap_fbdev.c

Source group: `group-001757-72868dae4e3d`
Grouped report: `Docs/researches/groups/group-001757-72868dae4e3d_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/omap_fbdev.c`
Legacy fbdev emulation on top of DRM, with optional DMM-backed ywrap scrolling. It allocates a WC scanout GEM BO, builds a framebuffer, pins it permanently for fbdev mmap, wires deferred I/O, and optionally uses `omap_gem_roll()` from a workqueue in `pan_worker()`. Depends on DRM fb-helper/client APIs, OMAP framebuffer/GEM code, and DMM availability; integration role is compatibility support for console/userspace fbdev consumers. Risks: permanent pinning is a known tradeoff, ywrap depends on DMM presence and page-aligned pitch, and pan may run from atomic context via deferred work.
