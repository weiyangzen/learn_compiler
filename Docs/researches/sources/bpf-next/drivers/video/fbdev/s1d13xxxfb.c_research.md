# Research: sources/bpf-next/drivers/video/fbdev/s1d13xxxfb.c

Source group: `group-003496-a0943213d443`
Grouped report: `Docs/researches/groups/group-003496-a0943213d443_research.md`

## `sources/bpf-next/drivers/video/fbdev/s1d13xxxfb.c`
Purpose: platform framebuffer driver for Epson S1D13xxx chips. It handles register/VRAM mapping, mode setup from current hardware state, colormap, blanking, y-pan, optional 2D bitblt acceleration on S1D13506, and PM save/restore.

Important symbols/configuration:
- Product tables: `s1d13xxxfb_prod_ids`, `s1d13xxxfb_prod_names`.
- Default fixed info: `s1d13xxxfb_fix`.
- Register access/init helpers: `s1d13xxxfb_readreg`, `s1d13xxxfb_writereg`, `s1d13xxxfb_runinit`.
- Display control: `lcd_enable`, `crt_enable`.
- Mode/color path: `s1d13xxxfb_set_par`, `s1d13xxxfb_setcolreg`, `s1d13xxxfb_fetch_hw_state`.
- Accel path: `s1d13xxxfb_bitblt_copyarea`, `s1d13xxxfb_bitblt_solidfill`, with a global `s1d13xxxfb_bitblt_lock`.
- Two fb-op tables: generic and S1D13506-accelerated.

Dependencies:
- Linux platform/fb/PM/MMIO APIs.
- Public chip register definitions from `<video/s1d13xxxfb.h>`.
- Optional board-specific `platform_data` init/suspend/resume hooks.

Integration role:
- Self-contained non-PCI fbdev driver for embedded Epson controllers.
- `probe()` maps VRAM/register resources, optionally runs platform init tables, reads hardware state back into `fb_info`, and registers the framebuffer.

Risks:
- The file explicitly lacks a real `check_var()`; `set_par()` trusts `info->var` and only supports 4/8/16bpp.
- `set_par()` computes `line_length` from `xres`, not `xres_virtual`, which is a visible mismatch risk for panning/virtual modes.
- Bitblt code busy-waits on hardware completion and is guarded by a single global spinlock, limiting concurrency and making timeouts coarse.
- Suspend/resume only saves registers by default; framebuffer save is compiled out with `#if 0`, so screen contents are not preserved.
- If both LCD and CRT are enabled, the driver warns and unilaterally prefers LCD rather than modeling dual-head operation.

Study notes:
- `s1d13xxxfb_fetch_hw_state()` is the key entry point for understanding how this driver reconstructs software state from already-programmed hardware.
- Acceleration support is intentionally narrow and tied to product ID selection in `probe()`.
