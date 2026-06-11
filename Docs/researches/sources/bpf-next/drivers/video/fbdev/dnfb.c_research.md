# Research: sources/bpf-next/drivers/video/fbdev/dnfb.c

Source group: `group-003484-865bbd12fc7b`
Grouped report: `Docs/researches/groups/group-003484-865bbd12fc7b_research.md`

## `sources/bpf-next/drivers/video/fbdev/dnfb.c`
Apollo mono framebuffer platform driver with a fixed 1280x1024, 1bpp packed-pixel mode and a custom hardware-assisted `dnfb_copyarea()`. Important symbols are the `AP_*` control-register definitions, `dn_fb_ops`, static mode/fix tables, and `dnfb_probe()` which registers the fb and then programs the device registers. Dependencies are Apollo-specific I/O helpers and platform detection; visible risks are direct use of `smem_start` as `screen_base` without an ioremap in this file and the lack of a remove path/teardown.
