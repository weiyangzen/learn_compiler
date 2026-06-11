# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_drv.c

Source group: `group-001806-cbd446e31859`
Grouped report: `Docs/researches/groups/group-001806-cbd446e31859_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_drv.c`
- Purpose: top-level component-master DRM driver for Allwinner display pipelines, including pipeline discovery from DT graphs and DRM device lifecycle.
- Important symbols: `sun4i_drv_driver`, `sun4i_drv_bind()` / `sun4i_drv_unbind()`, BFS-like DT traversal helpers `sun4i_drv_traverse_endpoints()` / `sun4i_drv_add_endpoints()`, node classification predicates, and platform probe/remove/shutdown.
- Dependencies: DRM GEM DMA/fbdev/probe helpers, component framework, reserved memory, aperture removal, OF graph utilities, local frontend/TCON/TCON_TOP match tables.
- Integration role: root driver for `allwinner,*-display-engine` compatibles. It builds a component match list from pipeline phandles, binds all subcomponents, initializes framebuffer/mode_config/vblank, and registers the DRM device.
- Risks: pipeline discovery code is nontrivial and DT-dependent; comments explain why breadth-first order matters for correct encoder-to-CRTC matching. Disabled frontends are specially traversed but not added, so DT mistakes can create hard-to-debug partial pipelines.
- Study notes: dumb-buffer creation enforces even pitch for YUV compatibility. The driver deliberately caps DMA to 32-bit even where newer DE cores can do 40-bit.
