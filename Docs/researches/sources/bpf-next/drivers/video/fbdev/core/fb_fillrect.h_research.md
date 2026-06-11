# Research: sources/bpf-next/drivers/video/fbdev/core/fb_fillrect.h

Source group: `group-003482-16b20b8a5e95`
Grouped report: `Docs/researches/groups/group-003482-16b20b8a5e95_research.md`

## `sources/bpf-next/drivers/video/fbdev/core/fb_fillrect.h`
Purpose: header-only generic rectangle fill/XOR engine for packed-pixel framebuffers. Important symbols/config: `struct fb_pattern`, `pixel_to_pat()`, `bitfill()`, `bitinvert()`, `fb_fillrect_static()`, `fb_fillrect_rotating()`, and top-level `fb_fillrect()`. Dependencies/integration: uses `fb_draw.h` primitives and palette lookup; called via `cfb_fillrect()`. Risks: pattern generation varies sharply by bpp, especially for non-power-of-two layouts like 24 bpp where rotation is required, and reverse-byte handling changes whether patterns need swabbing. Study notes: split the logic into two cases: static word-repeating pattern vs. rotating pattern, then map ROP_COPY vs. ROP_XOR.
