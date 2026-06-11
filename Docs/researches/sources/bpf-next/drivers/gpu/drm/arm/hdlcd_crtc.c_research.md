# Research: sources/bpf-next/drivers/gpu/drm/arm/hdlcd_crtc.c

Source group: `group-001611-7827dee3f1a2`
Grouped report: `Docs/researches/groups/group-001611-7827dee3f1a2_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/hdlcd_crtc.c`
Defines HDLCD CRTC and primary plane behavior for a simple RGB scanout engine: mode programming writes timing/polarity/bus/pixel-format registers, atomic enable/disable gates the pixel clock and vblank, and the plane update path only programs base/stride/line count. Key symbols are `supported_formats[]`, `hdlcd_set_pxl_fmt()`, `hdlcd_crtc_mode_set_nofb()`, `hdlcd_plane_atomic_check()`, and `hdlcd_setup_crtc()`. Dependencies are DRM atomic helpers, DMA GEM framebuffer helpers, and register macros from `hdlcd_regs.h`; risk areas are the limited format table, no scaling support, the early return inside `for_each_new_crtc_in_state`, and `WARN_ON(!format)` degrading unsupported formats to a no-op rather than a hard failure.
