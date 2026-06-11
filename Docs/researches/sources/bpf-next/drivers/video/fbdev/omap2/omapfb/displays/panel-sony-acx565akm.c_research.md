# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/panel-sony-acx565akm.c

Source group: `group-003491-eb06cc447248`
Grouped report: `Docs/researches/groups/group-003491-eb06cc447248_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/panel-sony-acx565akm.c`
Purpose: SPI-controlled OMAP DSS panel driver for Sony ACX565AKM and a few ID-compatible variants on an SDI input path, with backlight and CABC support.

Important symbols/configuration: `struct panel_drv_data` owns DSS device state, SPI handle, reset GPIO, timings, boot-detected panel capabilities (`has_bc`, `has_cabc`), guard timers, and backlight device. `acx565akm_panel_timings` is the default 800x480 mode. `acx565akm_transfer()` implements the panel’s unusual 9/10-bit SPI framing, including dummy-clock handling for reads. Power sequencing is centered in `set_sleep_mode()`, `acx565akm_panel_power_on()`, and `acx565akm_panel_power_off()`. Sysfs attributes `cabc_mode` and `cabc_available_modes` expose content-adaptive backlight control.

Dependencies: Linux SPI, GPIO descriptor, backlight, OF, scheduler/jiffies APIs, and OMAP DSS SDI ops (`connect`, `enable`, `set_timings`, `set_datapairs`, `disable`). Uses `omapdss_of_find_source_for_first_ep()` and `omapdss_register_display()` for graph integration.

Integration role: Bridges DT-described SPI panel hardware into the OMAP DSS display model. It can inherit a bootloader-enabled panel, detect the exact panel ID, register a backlight device, and surface a display endpoint to the DSS core.

Risks: The driver depends on strict timing gaps between reset/sleep commands; failures here likely produce flaky bring-up. The reset GPIO polarity comment shows real DT compatibility baggage. `sysfs_remove_group()` is called unconditionally in remove and on some error paths even when CABC may not exist, so cleanup assumptions matter. SPI transfer helpers log but generally do not propagate low-level read/write failures except in higher-level probe/enable stages.

Study notes: Follow the probe path first: OF source lookup -> reset GPIO -> boot-state detection -> panel ID -> backlight/sysfs -> DSS registration. Then compare the boot-enabled path versus cold enable path; the driver intentionally avoids reinitializing an already-enabled panel.
