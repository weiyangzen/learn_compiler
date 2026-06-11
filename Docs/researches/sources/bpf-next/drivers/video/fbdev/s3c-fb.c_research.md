# Research: sources/bpf-next/drivers/video/fbdev/s3c-fb.c

Source group: `group-003497-aafdcad2e3ec`
Grouped report: `Docs/researches/groups/group-003497-aafdcad2e3ec_research.md`

## `sources/bpf-next/drivers/video/fbdev/s3c-fb.c`
- Purpose: Samsung FIMD platform framebuffer driver; exposes one `fb_info` per hardware window, with window 0 also governing global LCD timing/output state. Core state lives in `struct s3c_fb`, per-window state in `struct s3c_fb_win`, and SoC/window capability tables in `s3c_fb_variant` / `s3c_fb_win_variant`.
- Important logic: `s3c_fb_check_var()` normalizes requested formats into hardware encodings, `s3c_fb_set_par()` programs buffer addresses/OSD/WINCON/alpha/blend state, `s3c_fb_blank()` and `s3c_fb_enable()` coordinate per-window enablement with runtime PM, and `s3c_fb_wait_for_vsync()` exposes `FBIO_WAITFORVSYNC` via IRQ-backed waitqueue state.
- Dependencies/integration/risk: tightly coupled to platform data (`struct s3c_fb_platdata`, `setup_gpio`, per-window config), Samsung register macros from `<video/samsung_fimd.h>`, clocks, DMA WC memory, and runtime PM. Risk areas are shadow register protection ordering, bpp aliasing to 32bpp formats, palette writes done directly despite comment history about deferred updates, and error paths in `s3c_fb_probe_win()` that allocate resources before all later steps succeed.
