# Research: sources/bpf-next/drivers/video/fbdev/omap/omapfb_main.c

Source group: `group-003490-ef3d1f3e2c0c`
Grouped report: `Docs/researches/groups/group-003490-ef3d1f3e2c0c_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap/omapfb_main.c`
Purpose: core omapfb driver for OMAP1-style framebuffer devices. It binds platform device + panel + controller, manages fb_info instances, ioctls/sysfs, mode setting, memory sizing, notifier clients, blanking, and module parameters.

Important symbols/configuration: global defaults from module params (`def_vram`, `def_vxres`, `def_rotate`, `manual_update`); `ctrls[]` includes `omap1_int_ctrl` and optional `hwa742_ctrl`; `ctrl_init()`, `ctrl_change_mode()`, and `omapfb_do_probe()` drive the lifetime; `set_fb_var()` and `set_color_mode()` validate/translate fb_var into omapfb color formats; ioctl dispatcher exposes OMAPFB-specific ops like update-window, plane setup, memory setup, color key, and tests; sysfs groups expose caps/panel/controller/backlight info.

Dependencies/integration role: consumes `omapfb.h`, `lcdc.h`, platform data (`ctrl_name`), notifier chains, and the registered `lcd_panel`. It is the top-level fbdev-facing integration point for the older OMAP display stack.

Risks: many global singletons (`fbdev_pdev`, `fbdev_panel`, `omapfb_dev`) imply only one active instance; state machine cleanup is manual and fragile; some user input paths return errors but still mutate inputs; old-style fbdev ioctl/API surface is large and sparsely validated.

Study notes: `omapfb_do_probe()` is the best entry point for architecture; follow it through controller init, plane init, `ctrl_change_mode()`, update mode, and panel enable.
