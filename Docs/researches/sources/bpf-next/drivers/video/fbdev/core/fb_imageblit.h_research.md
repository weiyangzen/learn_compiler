# Research: sources/bpf-next/drivers/video/fbdev/core/fb_imageblit.h

Source group: `group-003482-16b20b8a5e95`
Grouped report: `Docs/researches/groups/group-003482-16b20b8a5e95_research.md`

## `sources/bpf-next/drivers/video/fbdev/core/fb_imageblit.h`
Purpose: header-only generic image blitter handling 1bpp bitmap glyphs and 8bpp color images across many framebuffer layouts. Important symbols/config: iterators (`fb_bitmap_iter`, `fb_color_iter`, `fb_bitmap4x_iter`), `fb_bitblit()`, `fb_color_imageblit()`, `fb_bitmap*_imageblit()` fast paths, and top-level `fb_imageblit()`. Dependencies/integration: uses `fb_draw.h`, palette lookup, endian/reverse-pixel helpers, and is invoked through `cfb_imageblit()`. Risks: many specialized fast paths depend on width alignment and `BITS_PER_LONG`; mistakes here affect console glyph rendering and logos, especially on exotic endian or sub-byte pixel formats. Study notes: first distinguish `image->depth == 1` vs. color image, then note the optimized 1/2/4-pixels-per-word paths.
