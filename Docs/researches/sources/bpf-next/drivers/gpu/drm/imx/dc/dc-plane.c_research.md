# Research: sources/bpf-next/drivers/gpu/drm/imx/dc/dc-plane.c

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dc/dc-plane.c`
- Purpose: primary-plane implementation that programs fetch units and layerblend blocks for framebuffer scanout.
- Important symbols: `dc_plane_atomic_check()`, `dc_plane_atomic_update()`, `dc_plane_atomic_disable()`, `dc_plane_init()`, max pitch/pixel-count constants.
- Dependencies: DRM atomic/plane/framebuffer DMA helpers, fetch-unit ops, layerblend/extdst/constframe helpers.
- Integration role: connects DRM plane state to hardware by programming source address/stride/format and then routing layerblend output into ExtDst.
- Risks: format support is currently only `XRGB8888`; source dimensions and pitch are tightly bounded and 4-byte aligned; plane index is used to choose FU/CF/LB/ED objects.
- Study notes: disable path switches ExtDst back to constframe instead of leaving stale layerblend input active.
