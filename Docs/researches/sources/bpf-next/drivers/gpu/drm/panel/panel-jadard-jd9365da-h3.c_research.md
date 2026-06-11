# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-jadard-jd9365da-h3.c

Source group: `group-001761-f0bfc4c48481`
Grouped report: `Docs/researches/groups/group-001761-f0bfc4c48481_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-jadard-jd9365da-h3.c`
- Purpose: large multi-panel DRM MIPI-DSI driver for JD9365DA-H3-based panels, with per-panel timing plus per-panel vendor init scripts.
- Important symbols: `struct jadard_panel_desc` is richer than the earlier drivers: it includes mode, lanes/format, init callback, optional mode flags, and many power/timing booleans/delays (`lp11_before_reset`, `reset_before_power_off_vcioo`, etc.). `jadard_enable_standard_cmds()` unlocks vendor commands before page programming.
- Configuration/data: supported compatibles include Radxa, Chongzhou, Kingdisplay, Melfas, Anbernic, and Taiguan panels. Several descriptors reuse the same geometry but differ in init sequences and timing behavior. Some descriptors rely on default DSI flags, while `anbernic_rgds_display_desc` overrides them explicitly.
- Dependencies/integration: uses two regulators (`vdd`, `vccio`), reset GPIO, OF orientation, panel backlight, and DSI multi helpers. The descriptor `init()` callback owns the actual command script and typically also performs `exit_sleep_mode`/`set_display_on`, while generic `jadard_prepare()` only handles regulators/reset and then dispatches to the callback.
- Risks/study notes: `jadard_prepare()` has no cleanup path after regulators are enabled; if `mipi_dsi_dcs_nop()` or the init callback fails, rails stay on until some later external recovery. Like `panel-ilitek-ili9881c.c`, this file is highly table/script driven and therefore fragile to transcription mistakes. The Anbernic path is notable because it changes one register based on the specific compatible (`top` vs `bottom`) using `of_device_is_compatible()` inside the init routine.
