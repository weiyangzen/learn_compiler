# Research: sources/bpf-next/drivers/video/fbdev/s3fb.c

Source group: `group-003497-aafdcad2e3ec`
Grouped report: `Docs/researches/groups/group-003497-aafdcad2e3ec_research.md`

## `sources/bpf-next/drivers/video/fbdev/s3fb.c`
- Purpose: PCI fbdev driver for older S3 Trio/Virge chips, mixing VGA register programming, svga helpers, optional DDC, and text/graphics mode support. `struct s3fb_info` tracks chip identity, saved VGA state, pseudo-palette, open refcount, and optional DDC bus/MMIO state.
- Important logic: `s3fb_check_var()` validates formats/timings/memory against `s3fb_formats` and PLL limits; `s3fb_set_par()` is the main mode-set path with large chip-specific register sequences; `s3fb_open()` / `s3fb_release()` snapshot/restore VGA state around first/last user; blit helpers special-case 4bpp planar/packed paths for faster operations than generic `cfb_*`.
- Dependencies/integration/risk: depends on `linux/svga.h`, VGA register helpers, PCI BAR 0 linear framebuffer mapping, optional `CONFIG_FB_S3_DDC` bit-banged I2C, and fb mode parsing. Main risks are heavy undocumented magic register programming, chip-family branching in mode setup, silent alignment assumptions in custom blitters, and suspend/resume correctness hinging on `ref_count` rather than a more explicit hardware ownership model.
