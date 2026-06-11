# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-ilitek-ili9881c.c

Source group: `group-001761-f0bfc4c48481`
Grouped report: `Docs/researches/groups/group-001761-f0bfc4c48481_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-ilitek-ili9881c.c`
- Purpose: DRM MIPI-DSI panel driver for many ILI9881C-based panels. The file is mostly a framework around large per-panel register/init tables plus per-panel timing/mode descriptors.
- Important symbols: `struct ili9881c_instr` models either page switches or register writes; `struct ili9881c_desc` binds init table, display mode, DSI flags, default address mode, and lane count; `struct ili9881c` stores panel/runtime state including regulator, reset GPIO, orientation, and address mode.
- Configuration/data: each supported panel has a `*_init[]` command table, `*_default_mode`, and `*_desc`; compatible strings in `ili9881c_of_match[]` select the descriptor. Power/reset sequencing is centralized in `ili9881c_prepare()`, which replays the descriptor’s init program then exits sleep and turns the display on.
- Dependencies/integration: depends on DRM panel + MIPI-DSI helpers, regulator/GPIO APIs, `of_drm_get_panel_orientation()`, and panel backlight lookup via `drm_panel_of_backlight()`. `ili9881c_get_modes()` duplicates the descriptor mode and derives subpixel order from `address_mode`.
- Risks/study notes: this driver is table-driven and therefore copy/paste sensitive; several init tables contain duplicate register writes and opaque vendor values with little semantic validation. More importantly, some descriptors omit `.lanes` (`kd050hdfia020_desc`, `tl050hdv35_desc`, `am8001280g_desc`), so `dsi->lanes` becomes zero unless the host tolerates it. Orientation handling is notable: bottom-up panels flip `address_mode` with `^= 0x03` and then normalize the exported orientation.
