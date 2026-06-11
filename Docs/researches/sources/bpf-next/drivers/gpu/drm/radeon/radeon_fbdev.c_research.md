# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_fbdev.c

Source group: `group-001789-86fc15e1991e`
Grouped report: `Docs/researches/groups/group-001789-86fc15e1991e_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_fbdev.c`
- Purpose: fbdev emulation layer on top of DRM/KMS, including pinned VRAM fb allocation, fb_info lifecycle, and runtime PM hooks for fb open/release.
- Important symbols/configuration: `radeon_fbdev_create_pinned_object()`, `radeon_fbdev_destroy_pinned_object()`, `radeon_fbdev_driver_fbdev_probe()`, `radeon_fbdev_fb_open()/release()/destroy()`, `radeon_fbdev_fb_ops`.
- Dependencies: DRM fb-helper APIs, GEM framebuffer helpers, Radeon BO pin/kmap/tiling helpers, runtime PM, and scanout alignment from `radeon_align_pitch()`.
- Integration role: Provides the boot console / legacy fbdev compatibility surface after KMS init. It allocates a scanout-capable pinned BO, wraps it in a DRM framebuffer, and exposes it via `fb_info`.
- Risks: BO is forced into VRAM and pinned, so this consumes precious pinned VRAM. The `fb_tiled` path is compiled but hardcoded `false`, suggesting limited/no tiled fbcon use here. Open path treats `-EACCES` from runtime PM specially.
- Study notes: Useful for following how a BO becomes an actual console framebuffer: allocate BO, pin/kmap it, initialize `drm_framebuffer`, fill `fb_info`, then expose MMIO-visible aperture offsets.
