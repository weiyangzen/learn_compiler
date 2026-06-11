# Research: sources/bpf-next/drivers/gpu/drm/drm_format_helper.c

Source group: `group-001631-23fabd411282`
Grouped report: `Docs/researches/groups/group-001631-23fabd411282_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_format_helper.c`
- Purpose: DRM framebuffer copy, byte-swap, and format-conversion helpers, primarily optimized around XRGB8888 source data and `iosys_map` destinations.
- Important symbols:
  - Conversion-state API: `drm_format_conv_state_init()`, `copy()`, `reserve()`, `release()` manage reusable temporary buffers.
  - Copy helpers: `drm_fb_clip_offset()`, `drm_fb_memcpy()`, `drm_fb_swab()`.
  - Core transform engines: `__drm_fb_xfrm()`, `__drm_fb_xfrm_toio()`, `drm_fb_xfrm()`.
  - Packed conversion line helpers: `drm_fb_xfrm_line_32to8/16/24/32`.
  - Exported format conversions: many `drm_fb_xrgb8888_to_*` routines plus `drm_fb_argb8888_to_argb4444()`, grayscale/mono/gray2 conversions.
- Dependencies: `iosys_map`, framebuffer format metadata, `drm_format_internal.h` pixel converters, `memcpy_toio()`, clipping rectangles.
- Integration role: common implementation used by simple display drivers that accept only a native format but want to advertise more common userspace formats like XRGB8888.
- Risks:
  - Most helpers state `TODO` for multi-plane support; many paths effectively assume single-plane RGB input.
  - Some functions assume source is CPU-memory, not I/O memory.
  - Cached-vs-uncached source hint materially changes performance; wrong hints hurt throughput.
  - Mono/gray2 helpers assume `DRM_FORMAT_XRGB8888` and do their own line scratch allocation.
- Study notes: the line helpers pack pixels in endian-aware batches for speed. The conversion-state object exists to amortize scratch allocation across repeated clip conversions.
