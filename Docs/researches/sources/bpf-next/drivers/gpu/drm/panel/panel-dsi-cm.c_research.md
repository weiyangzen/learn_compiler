# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-dsi-cm.c

Source group: `group-001759-6a06f5016eec`
Grouped report: `Docs/researches/groups/group-001759-6a06f5016eec_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-dsi-cm.c`
- Purpose: generic DSI command-mode panel driver for a small set of legacy panels, with DCS-based power-up, brightness control, ID reads, and optional TE support.
- Important symbols/config: `struct dsic_panel_data` defines geometry, refresh, physical size, HS/LP rates, and TE capability; `struct panel_drv_data` adds mutex protection, guard timers (`hw_guard_*`), regulators `vpnl`/`vddi`, reset GPIO, optional native or external backlight, and a single synthesized `drm_display_mode`.
- Dependencies/integration: uses DRM panel, MIPI-DSI DCS helpers, Linux backlight, sysfs attributes (`num_dsi_errors`, `hw_revision`), and DT matching (`taal`, `himalaya`, `droid4-panel`). Probe either reuses an external backlight from DT or registers a DSI-brightness-backed raw backlight device.
- Risks: mode timing is synthesized as `xres * yres * refresh / 1000` with no blanking, which is only acceptable because this is command-mode plumbing rather than a full video-timing model; prepare/enable and sysfs DCS reads rely on `enabled` state and mutex discipline, so sequencing bugs would surface as read/write failures rather than compile-time issues.
- Study notes: `dsicm_power_on()` is the key bring-up path; `hw_guard_wait()` and `hw_guard_start()` enforce DCS sleep in/out timing; `dsicm_probe_of()` shows the expected DT contract and how panel data drives DSI rates and connector mode setup.
