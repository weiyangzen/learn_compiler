# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-boe-tv101wum-nl6.c

Source group: `group-001759-6a06f5016eec`
Grouped report: `Docs/researches/groups/group-001759-6a06f5016eec_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-boe-tv101wum-nl6.c`
- Purpose: multi-panel DRM MIPI-DSI driver covering several BOE/AUO/Innolux/Starry 10.1"-11" panels through one `panel_desc` abstraction plus per-panel init sequences.
- Important symbols/config: `struct panel_desc` carries fixed mode, size, bpc, DSI format/flags/lanes, `init()` callback, and quirks `discharge_on_disable` / `lp11_before_reset`; `struct boe_panel` binds DSI, four regulators (`pp3300`, `pp1800`, `avdd`, `avee`), enable/reset GPIO, and orientation. Large `*_init()` functions are raw vendor DCS tables, mostly for NT36523-based panels via page switching.
- Dependencies/integration: plugs into DRM panel + MIPI-DSI core, sources backlight/orientation from DT, configures `dsi->lanes/format/mode_flags` from the matched `of_device_id`, and exposes one preferred fixed mode per compatible.
- Risks: init helpers use `mipi_dsi_dcs_write_seq_multi()` but mostly return `0` instead of `ctx.accum_err`, so DCS programming failures can be silently ignored; `boe_panel_prepare()` rollback misses disabling `pp3300` on some error paths after `pp1800`/`avdd` failures; the driver is heavily dependent on opaque magic command tables and strict rail/reset timing.
- Study notes: focus on `boe_panel_prepare()/unprepare()/disable()` for power sequencing, `boe_panel_get_modes()` for connector metadata/orientation, and how `boe_of_match` selects different `panel_desc` instances without changing the common lifecycle code.
