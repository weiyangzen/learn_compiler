# Research: sources/bpf-next/drivers/video/fbdev/mb862xx/mb862xxfb_accel.c

Source group: `group-003488-150030b6da1d`
Grouped report: `Docs/researches/groups/group-003488-150030b6da1d_research.md`

## `sources/bpf-next/drivers/video/fbdev/mb862xx/mb862xxfb_accel.c`
Adds 2D acceleration for supported MB862xx variants by encoding hardware FIFO command streams for copy, fill, and image blit operations, then wiring them into `fb_ops` via `mb862xxfb_init_accel()`. Key symbols are `mb862xxfb_write_fifo()`, `mb86290fb_copyarea()`, the three `imageblit` encoders for 1/8/16bpp, and `mb86290fb_fillrect()`; dependencies include the command/register definitions in `mb862xxfb_accel.h` and the MMIO macros from `mb862xxfb.h`. Risks/study notes: the FIFO writer uses a static `free` counter shared across calls, command packing is endian-sensitive, and unsupported formats fall back to software helpers.
