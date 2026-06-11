# Research: sources/bpf-next/drivers/video/fbdev/geode/display_gx1.c

Source group: `group-003484-865bbd12fc7b`
Grouped report: `Docs/researches/groups/group-003484-865bbd12fc7b_research.md`

## `sources/bpf-next/drivers/video/fbdev/geode/display_gx1.c`
Display-controller backend for Geode GX1. It provides low-level config-space access (`gx1_read_conf_reg()` guarded by `gx1_conf_reg_lock`), derives the GX base and framebuffer size from chipset registers, programs timing/output registers in `gx1_set_mode()`, and exposes palette writes via `gx1_set_hw_palette_reg()` and `gx1_dc_ops`. Dependencies are `geodefb.h`, `display_gx1.h`, MMIO DC registers, and `vid_ops`; visible study points are the hardcoded `dclk_div = 1` path and GX1-specific RGB666 hardware palette format.
