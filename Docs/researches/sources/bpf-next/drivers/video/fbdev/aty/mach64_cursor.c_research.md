# Research: sources/bpf-next/drivers/video/fbdev/aty/mach64_cursor.c

Source group: `group-003479-5f2b44d5023f`
Grouped report: `Docs/researches/groups/group-003479-5f2b44d5023f_research.md`

## `sources/bpf-next/drivers/video/fbdev/aty/mach64_cursor.c`
- Purpose: hardware cursor support for CT/VT/GT/LT-class Mach64 chips, including cursor image upload, color programming, and on-screen positioning.
- Important symbols/configuration: `atyfb_cursor()` handles `FB_CUR_*` requests; `cursor_bits_lookup[]` converts 1bpp source/mask nybbles into Mach64 2bpp cursor encoding; `comp()` pads partial bytes with transparent pattern; `aty_init_cursor()` reserves the last framebuffer page for cursor storage and installs `fb_cursor`.
- Dependencies: uses fbdev cursor ABI (`struct fb_cursor`), MMIO writes to `CUR_*` and `GEN_TEST_CNTL`, and `info->sprite` storage set up from framebuffer memory. It respects `CRTC_DBL_SCAN_EN` and blocks use on SPARC when the device is mmapped.
- Integration role: optional add-on installed by `atyfb_base.c` for integrated chips when acceleration is enabled. It also shrinks available `smem_len` by one page to carve out cursor backing storage.
- Risks: cursor memory placement is manual and architecture-dependent; off-screen negative positioning is handled by offset arithmetic that must stay consistent with hardware semantics; shape upload assumes 64x64/1024-byte hardware format and could misrender if alignment assumptions break.
- Study notes: the long comment accurately describes hardware cursor encoding and placement rules; use it alongside `atyfb_cursor()` to understand why offsets and doubled scanline handling are written the way they are.
