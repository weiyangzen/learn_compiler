# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/panel-tpo-td028ttec1.c

Source group: `group-003491-eb06cc447248`
Grouped report: `Docs/researches/groups/group-003491-eb06cc447248_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/panel-tpo-td028ttec1.c`
Purpose: SPI initialization driver for the Toppoly TD028TTEC1 panel on a DPI video path.

Important symbols/configuration: `struct panel_drv_data` stores the DSS device, upstream DPI source, selected video timings, optional `data_lines`, and SPI device. `td028ttec1_panel_timings` defines 480x640 timing. `jbt_ret_write_0()`, `jbt_reg_write_1()`, and `jbt_reg_write_2()` encode the panel’s 9-bit SPI command/data protocol. `enum jbt_register` documents the panel controller register map. `td028ttec1_panel_enable()` is effectively a hard-coded register script for exiting standby, configuring panel analog/display parameters, and turning the display on.

Dependencies: Linux SPI and delay APIs plus OMAP DSS DPI ops. Device-tree integration uses `omapdss_of_find_source_for_first_ep()`; registration uses `omapdss_register_display()`.

Integration role: Acts as a simple panel-side sequencer layered on top of the generic OMAP DSS DPI manager. DSS handles pixel timing transport; this driver only pushes the controller initialization/shutdown sequence over SPI and exposes the panel as a DSS display.

Risks: Enable is a long linear script with cumulative `r |= ...`; one early transfer failure does not stop later writes, so fault localization is coarse. There is no explicit locking around enable/disable. `data_lines` exists but is never populated from the shown code, so any non-default wiring must come from unseen initialization or stays zero.

Study notes: The main value is the register programming order. Read `td028ttec1_panel_enable()` alongside the register enum; it is the panel datasheet translated almost directly into code.
