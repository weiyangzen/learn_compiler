# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/panel-dsi-cm.c

Source group: `group-003490-ef3d1f3e2c0c`
Grouped report: `Docs/researches/groups/group-003490-ef3d1f3e2c0c_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/panel-dsi-cm.c`
Purpose: generic DSI command-mode panel driver for DSS, with DCS command helpers, TE-based updates, ULPS power management, backlight integration, sysfs diagnostics, memory read, and reset/recovery flows.

Important symbols/configuration: `panel_drv_data` is large and stateful, tracking DSI channel, backlight device, TE GPIO, ULPS timers, mutex, and update atomics; `dsicm_power_on()/power_off()` implement DSI bring-up and DCS init; `dsicm_update()` issues full-window updates and coordinates framedone callbacks or external TE IRQ start; `_dsicm_enable_te()`, `dsicm_enter_ulps()/exit_ulps()`, and `dsicm_memory_read()` expose advanced DSI behaviors; sysfs attributes report DSI error count, panel HW revision, and ULPS state/timeout.

Dependencies/integration role: depends on `omapfb_dss.h` DSI ops, `mipi_display.h` DCS constants, optional backlight framework, GPIO reset/TE lines, delayed work, and OF graph binding. It registers a DSS display with manual-update and tear-elimination capabilities.

Risks: complex state machine with multiple async domains (IRQ, workqueue, backlight ops, bus lock); some fields like `use_dsi_backlight` and `pin_config` are present but not visibly populated from DT here; update path currently resets window to full panel every frame despite parameters; recovery often falls back to hard reset.

Study notes: this is the richest file in the subset; read it as a DSI transport/panel-management example rather than a generic framebuffer panel.
