# Research: sources/bpf-next/drivers/gpu/drm/drm_draw.c

Source group: `group-001628-42c8d2416996`
Grouped report: `Docs/researches/groups/group-001628-42c8d2416996_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_draw.c`
- Purpose: tiny pixel-format conversion and software drawing helper for DRM codepaths that need to blit monochrome glyph/bitmap data or fill rectangles in mapped buffers.
- Important symbols/configuration: `drm_draw_can_convert_from_xrgb8888()`, `drm_draw_color_from_xrgb8888()`, `drm_draw_blit16/24/32()`, and `drm_draw_fill16/24/32()`.
- Dependencies: DRM FourCC format IDs, internal pixel-conversion helpers from `drm_format_internal.h`, `iosys_map` writes, and `drm_draw_is_pixel_fg()` from the paired internal header.
- Integration role: utility layer for simple software-rendered output into various framebuffer memory layouts, likely for text/glyph drawing or solid fills in generic DRM helpers.
- Risks: only a limited format set is supported, 24-bit writes are manual byte stores, and unsupported format conversion triggers `WARN_ONCE` and returns `0`. Callers must ensure `dpitch`, dimensions, and `scale` produce valid memory accesses.
- Study notes: all blit helpers treat the source as 1bpp foreground mask data; fill helpers ignore source entirely. `RGB888` and `XRGB8888` return the input word unchanged, while endian-sensitive 24-bit output is emitted bytewise.
