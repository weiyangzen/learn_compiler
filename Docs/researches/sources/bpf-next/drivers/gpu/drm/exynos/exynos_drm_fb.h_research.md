# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_fb.h

Source group: `group-001639-a26d435c5694`
Grouped report: `Docs/researches/groups/group-001639-a26d435c5694_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_fb.h`
- Minimal framebuffer header exporting Exynos framebuffer creation, DMA-address retrieval, and mode-config initialization.
- It depends directly on `exynos_drm_gem.h`, reflecting that Exynos framebuffers are built around Exynos GEM objects rather than custom framebuffer subclasses.
- Study notes: all interesting policy is in `exynos_drm_fb.c`; this file is primarily the bridge between GEM code, fbdev emulation, and scanout backends.
