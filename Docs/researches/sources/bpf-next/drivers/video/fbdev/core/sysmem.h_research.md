# Research: sources/bpf-next/drivers/video/fbdev/core/sysmem.h

Source group: `group-003484-865bbd12fc7b`
Grouped report: `Docs/researches/groups/group-003484-865bbd12fc7b_research.md`

## `sources/bpf-next/drivers/video/fbdev/core/sysmem.h`
Defines `struct fb_address` plus low-level helpers for word-oriented framebuffer access. `fb_address_init()` aligns `screen_buffer` down to machine-word width and records the intra-word bit offset; `fb_write_offset()`/`fb_read_offset()` then do raw `unsigned long *` accesses by word index. Dependencies are `struct fb_info`, `BITS_PER_LONG`, `BITS_PER_BYTE`, and aligned virtual framebuffer memory; visible risk is that these are unguarded raw accesses with no barriers or bounds checking.
