# Research: sources/bpf-next/drivers/gpu/drm/drm_draw_internal.h

Source group: `group-001628-42c8d2416996`
Grouped report: `Docs/researches/groups/group-001628-42c8d2416996_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_draw_internal.h`
- Purpose: private inline helpers and declarations for the software drawing helpers.
- Important symbols/configuration: `drm_draw_is_pixel_fg()` for 1bpp source-bit extraction, `drm_draw_get_char_bitmap()` for indexing a glyph bitmap within a `font_desc`, plus declarations for all conversion/blit/fill helpers.
- Dependencies: Linux font metadata, `iosys_map` forward declaration, basic integer types.
- Integration role: internal header used by DRM drawing code to keep hot-path bit tests inline and expose a compact helper API to sibling implementation files.
- Risks: `drm_draw_is_pixel_fg()` assumes valid bit-packed source layout and trusts `x/y/spitch`; misuse can index past the bitmap. `drm_draw_get_char_bitmap()` assumes character indexing directly maps into font data layout.
- Study notes: the two inline helpers explain the expected source representation for `drm_draw.c`: monochrome, byte-packed scanlines, and font bitmaps laid out as `height * pitch` per character.
