# Research: sources/bpf-next/drivers/video/fbdev/omap/lcd_mipid.c

Source group: `group-003490-ef3d1f3e2c0c`
Grouped report: `Docs/researches/groups/group-003490-ef3d1f3e2c0c_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap/lcd_mipid.c`
Purpose: SPI-driven panel driver for MIPI DBI-C / DCS compatible LCDs on OMAP1-era omapfb, with bootloader state detection, backlight callbacks, test support, and periodic ESD monitoring/recovery.

Important symbols/configuration: `struct mipid_device` carries SPI device, panel struct, mutex, reset GPIO, ESD work, and saved backlight state; `mipid_transfer()` implements 9-bit command/data SPI protocol; `send_init_string()`, `set_sleep_mode()`, and `set_display_state()` manage DCS state; `mipid_run_test()` uses `omapfb_write_first_pixel()` plus readback commands; `ls041y3_esd_check_*()` implement panel-specific diagnostics and recovery; `mipid_detect()` maps display IDs to `"lph8923"` or `"ls041y3"` and enables ESD logic.

Dependencies/integration role: depends on platform data `struct mipid_platform_data` for backlight hooks/data line count, SPI core, GPIO reset line, and omapfb panel registration. This is an omapfb panel, not a DRM panel.

Risks: manual `kzalloc_obj(*md)` plus an early `gpiod_get()` failure path leaks `md`; SPI framing is panel-specific and relies on 9-bit transfers; ESD recovery issues sleep commands from a workqueue and assumes controller responsiveness; `read_first_pixel()` only supports 16/24 data lines and `BUG()`s otherwise.

Study notes: this driver mixes transport control, panel init, health checking, and user-visible test interfaces in one file; compare with the newer omap2 panel drivers, which separate DSS transport more cleanly.
