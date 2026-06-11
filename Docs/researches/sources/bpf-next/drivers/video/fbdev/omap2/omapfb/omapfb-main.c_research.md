# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/omapfb-main.c

Source group: `group-003494-0b98984e28c4`
Grouped report: `Docs/researches/groups/group-003494-0b98984e28c4_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/omapfb-main.c`
- Purpose: main OMAP2/3 fbdev implementation that maps `fb_info` state onto OMAP DSS displays, overlays, VRFB-assisted rotation, framebuffer memory allocation, and platform-driver lifecycle.
- Important symbols/configuration: module params `mode`, `vram`, `rotate`, `vrfb`, `mirror`, `auto_update`, `auto_update_freq`; `omapfb_colormodes[]` is the core fbdev-to-DSS color mapping table; `omapfb_ops` defines the fbdev surface; `omapfb2_device` setup happens through `omapfb_probe()`.
- Dependencies: Linux fbdev core, DMA allocation APIs, OMAP DSS objects (`omap_dss_device`, overlays, managers), VRFB helpers from `<video/omapvrfb.h>`, and local helpers from `omapfb.h`.
- Integration role: validates fb modes (`check_fb_var`), derives physical addresses for rotation/panning (`omapfb_calc_addr`), programs overlays (`omapfb_setup_overlay` / `omapfb_apply_changes`), allocates/reallocates framebuffer memory, initializes displays, and creates sysfs hooks via `omapfb_create_sysfs()`.
- Risks: `omapfb_pan_display()` updates `fbi->var` before `omapfb_apply_changes()` and does not roll back on failure; VRFB reconfiguration notes “shouldn’t allow this when framebuffer is mmapped” but does not enforce it; `_setcolreg()` uses a hardcoded `OMAPFB_COLOR_RGB24U /* XXX */`, so palette behavior is only partially wired; many paths assume overlay/display callbacks are present and correct.
- Study notes: follow the mode path `fb_mode_to_dss_mode()` -> `check_fb_var()` -> `set_fb_fix()` -> `setup_vrfb_rotation()` -> `omapfb_apply_changes()`; the VRFB and DMA rotation offset calculators are separate and materially different.
