# Research: sources/bpf-next/drivers/video/fbdev/hitfb.c

Source group: `group-003485-c1d034407d7f`
Grouped report: `Docs/researches/groups/group-003485-c1d034407d7f_research.md`

## `sources/bpf-next/drivers/video/fbdev/hitfb.c`
- Platform fbdev driver for the Hitachi HD64461 LCD controller; exposes 8bpp pseudocolor or 16bpp RGB565, supports y-panning, DPMS-style blanking, and uses the controller’s bitblt engine for fill/copy acceleration.
- Important functions are the low-level register wrappers, `hitfb_accel_*()` helpers, `hitfb_check_var()`, `hitfb_set_par()`, `hitfb_pan_display()`, and `hitfb_setcolreg()`; hardware register definitions come from `asm/hd64461.h`.
- Study notes: address math is built around fixed `WIDTH 640`, so stride assumptions are strong; the driver treats MMIO/VRAM offsets as directly addressable physical mappings rather than performing local mapping here; suspend/resume simply blanks/unblanks and toggles controller standby bits.
