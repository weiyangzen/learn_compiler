# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/core.c

Source group: `group-003491-eb06cc447248`
Grouped report: `Docs/researches/groups/group-003491-eb06cc447248_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/core.c`
Purpose: Top-level OMAP DSS platform driver and subsystem bootstrap/shutdown entry point.

Important symbols/configuration: Global `core` stores the DSS core platform device and default display name. `omapdss_get_default_display_name()`, `omapdss_get_version()`, `dss_get_core_pdev()`, and bus/pad helper wrappers expose board/platform data. Debugfs support is conditionally compiled behind `CONFIG_FB_OMAP2_DSS_DEBUGFS`; `dss_initialize_debugfs()` creates `omapdss/clk`. PM notifier `omap_dss_pm_notif()` suspends/resumes all registered displays. `omap_dss_init()` registers the core platform driver and then calls a config-dependent array of output-driver registration functions.

Dependencies: Platform device/driver APIs, PM notifier framework, debugfs, platform data (`struct omap_dss_board_info`), and subsystem-local output-driver init/uninit functions from other compilation units.

Integration role: Central bootstrap coordinator. It initializes feature tables, debugfs, PM behavior, and then registers the transport/output-specific platform drivers in a defined order.

Risks: This code assumes valid platform data for versioning and optional board callbacks. Initialization rollback depends on the registration/unregistration arrays staying in exact inverse order. Debugfs availability and PM notifier behavior change with config.

Study notes: The `dss_output_drv_reg_funcs` / `dss_output_drv_unreg_funcs` arrays are the architectural summary of transport blocks built into the subsystem.
