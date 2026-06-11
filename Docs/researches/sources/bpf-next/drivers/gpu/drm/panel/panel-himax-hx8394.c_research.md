# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-himax-hx8394.c

Source group: `group-001760-bef327741dfd`
Grouped report: `Docs/researches/groups/group-001760-bef327741dfd_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-himax-hx8394.c`
- Purpose: shared HX8394/HX8399-family DRM MIPI-DSI panel driver with per-panel init sequences and one mode per panel.
- Important symbols: `struct hx8394`, `struct hx8394_panel_desc`, panel-specific init functions (`hsd060bhw4_init_sequence`, `powkiddy_x55_init_sequence`, `mchp_ac40t08a_init_sequence`, `hl055fhav028c_init_sequence`), and standard panel ops `prepare/enable/disable/unprepare`.
- Configuration/data: descriptors define DSI lane count, mode flags, pixel format, and init callback. Compatible table covers HannStar, Huiling, Powkiddy, and Microchip panels.
- Dependencies: regulators `vcc`/`iovcc`, optional reset GPIO, panel orientation from DT, DRM panel and DSI helpers.
- Integration role: base model for simpler descriptor-driven DSI panel drivers; `enable()` runs init sequence then exits sleep and turns display on, while `prepare()` only powers rails and deasserts reset.
- Risks: support spans both HX8394 and HX8399 command sets under one file, so register naming is only partially accurate. Some init data uses undocumented commands. Failure handling in `enable()` attempts sleep-in recovery, but state remains largely panel-defined.
- Study notes: this file is the explicit ancestor for `panel-himax-hx83102.c`; the pattern is “probe wires desc -> enable runs desc->init_sequence”. Orientation is surfaced through `.get_orientation`.
