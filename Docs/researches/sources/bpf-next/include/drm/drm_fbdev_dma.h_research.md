# Research: sources/bpf-next/include/drm/drm_fbdev_dma.h

Source group: `group-003717-480b1d7f2eb7`
Grouped report: `Docs/researches/groups/group-003717-480b1d7f2eb7_research.md`

## `sources/bpf-next/include/drm/drm_fbdev_dma.h`
Tiny wrapper exposing a DMA-specific fbdev probe helper and macro `DRM_FBDEV_DMA_DRIVER_OPS` that wires `.fbdev_probe` when `CONFIG_DRM_FBDEV_EMULATION` is enabled. It depends on `drm_fb_helper` types only. Integration role is convenience composition for DMA-backed simple drivers. Risk is minimal; compile-time config entirely controls availability.
