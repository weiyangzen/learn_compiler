# Research: sources/bpf-next/drivers/video/fbdev/core/fb_copyarea.h

Source group: `group-003482-16b20b8a5e95`
Grouped report: `Docs/researches/groups/group-003482-16b20b8a5e95_research.md`

## `sources/bpf-next/drivers/video/fbdev/core/fb_copyarea.h`
Purpose: header-only generic packed-pixel copy engine for I/O or foreign-endian framebuffers, including overlap-safe forward/reverse paths. Important symbols/config: `fb_copy_aligned_*()`, `fb_copy_*()`, `fb_copyarea()`, `fb_no_reverse()`, `fb_reverse_long()`, and `fb_reverse_init()` interplay; behavior depends on `FB_REV_PIXELS_IN_BYTE`, host endianness, and `bits_per_pixel`. Dependencies/integration: builds on `fb_draw.h` and `cfbmem.h`, and is invoked through `cfb_copyarea()`. Risks: this is dense bit-twiddling code with multiple correctness dimensions: source/destination bit alignment, line stride, reverse-byte/reverse-pixel handling, and overlap direction. Study notes: read top-down from `fb_copyarea()` call setup, then aligned fast path, then generic forward/reverse path.
