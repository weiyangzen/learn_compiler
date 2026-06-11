# Research: sources/bpf-next/drivers/video/fbdev/controlfb.c

Source group: `group-003482-16b20b8a5e95`
Grouped report: `Docs/researches/groups/group-003482-16b20b8a5e95_research.md`

## `sources/bpf-next/drivers/video/fbdev/controlfb.c`
Purpose: PowerMac “control” framebuffer driver handling mode selection, VRAM banking, clock programming through CUDA/I2C-like control, colormap programming, panning, blanking, and mmap policy. Important symbols/config: `struct fb_par_control`, `struct fb_info_control`, `control_var_to_par()`, `control_set_hardware()`, `find_vram_size()`, `read_control_sense()`, `calc_clock_params()`, default boot options `vmode:`/`cmode:`, and PPC-specific cache invalidation helpers. Dependencies/integration: relies on Open Firmware device discovery, PPC platform details, NVRAM monitor defaults, ADB/CUDA for clock setup, mac mode helpers from `macmodes.h`, plus fbdev core registration and cmap APIs. Risks: lots of undocumented register math and magic numbers, VRAM size detection writes directly into presumed banks, only one device is supported globally (`control_fb`), and cleanup/register lifetime is manual rather than devm-managed. Study notes: the crucial flow is mode translation `fb_var_screeninfo` -> `fb_par_control` -> register image; `controlfb.h` is required context because register layouts and supported mode tables live there.
