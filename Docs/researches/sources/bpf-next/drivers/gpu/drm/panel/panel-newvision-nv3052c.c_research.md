# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-newvision-nv3052c.c

Source group: `group-001762-d11109cc0523`
Grouped report: `Docs/researches/groups/group-001762-d11109cc0523_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-newvision-nv3052c.c`
- Purpose: SPI/DBI DRM panel driver for NV3052C IPS LCD panels, with panel-specific register tables plus a shared common init table.
- Important symbols: `nv3052c_panel_info` packages modes, geometry, bus format/flags, and the per-panel `panel_regs`; `common_init_regs[]` holds gamma and GOA/pad-mapping setup shared by all supported panels.
- Configuration/integration: `probe()` uses `mipi_dbi_spi_init()`, a `"power"` regulator, a required `"reset"` GPIO, and external backlight via DT; connector type is DPI because the pixel stream is parallel even though control is DBI over SPI.
- Runtime flow: `prepare()` enables power, pulses reset, writes panel-specific regs first and common regs second, then exits sleep; `enable()` issues display-on and waits if a backlight exists; `disable()` / `unprepare()` send display-off/sleep-in and power down.
- Risks: all command writes are single-byte register/value transactions, so any controller requirement for grouped/atomic page changes depends entirely on table ordering; there is no extra settle delay between sleep-out and display-on beyond the caller lifecycle.
- Study notes: this file pairs well with `panel-newvision-nv3051d.c`: same vendor family, but one implementation uses DSI command transport and the other uses MIPI DBI over SPI.
