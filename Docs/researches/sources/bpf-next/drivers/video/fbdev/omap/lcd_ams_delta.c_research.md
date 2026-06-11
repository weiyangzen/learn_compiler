# Research: sources/bpf-next/drivers/video/fbdev/omap/lcd_ams_delta.c

Source group: `group-003490-ef3d1f3e2c0c`
Grouped report: `Docs/researches/groups/group-003490-ef3d1f3e2c0c_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap/lcd_ams_delta.c`
Purpose: board-specific LCD panel support for the Amstrad E3/Delta, combining an `lcd_class_device` backlight/power shim with a simple `lcd_panel` registration.

Important symbols/configuration: `ams_delta_lcd` packs contrast bits plus `AMS_DELTA_LCD_POWER`; `ams_delta_lcd_set_power()` toggles OMAP PWL registers; `ams_delta_lcd_set_contrast()` writes PWM level; `ams_delta_panel` defines fixed geometry/timings and enable/disable GPIO sequence via `gpiod_vblen`/`gpiod_ndisp`.

Dependencies/integration role: uses OMAP1 IO helpers (`omap_writeb()` to `OMAP_PWL_*`), optional `CONFIG_LCD_CLASS_DEVICE`, GPIO descriptors, and `omapfb_register_panel()`. Probe registers the panel and optionally an LCD class device named `"omapfb"`.

Risks: global static GPIO/device state means only one instance is expected; contrast writes are accepted even if power is off; timing values are hard-coded and not DT-driven.

Study notes: this is one of the old board-file era panels, much thinner than the controller code; compare with `lcd_palmte.c` for the minimal pure-panel variant.
