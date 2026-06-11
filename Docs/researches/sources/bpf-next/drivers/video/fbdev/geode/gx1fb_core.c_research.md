# Research: sources/bpf-next/drivers/video/fbdev/geode/gx1fb_core.c

Source group: `group-003485-c1d034407d7f`
Grouped report: `Docs/researches/groups/group-003485-c1d034407d7f_research.md`

## `sources/bpf-next/drivers/video/fbdev/geode/gx1fb_core.c`
- Top-level fbdev PCI driver for Geode GX1 + CS5530 video; owns mode selection, fb_info setup, BAR/MMIO mapping, module parameters (`mode`, `crt`, `panel`), and framebuffer registration.
- Key flow is `gx1fb_probe()` → `gx1fb_init_fbinfo()` → `gx1fb_map_video_memory()` → `fb_find_mode()` → `gx1fb_check_var()`/`gx1fb_set_par()`; hardware-specific work is delegated through `struct geodefb_par` ops (`gx1_dc_ops`, `cs5530_vid_ops`), and line pitch is quantized by `gx1_line_delta()` to 1K/2K/4K.
- Risks/study notes: error/remove cleanup looks inconsistent with requested PCI regions (`vid_regs` maps BAR0 but some cleanup paths release BAR1); `gx1fb_map_video_memory()` has several early-return leak paths; timing validation is explicitly missing (`FIXME`), so accepted modes are mostly constrained by tables/memory/panel bounds.
