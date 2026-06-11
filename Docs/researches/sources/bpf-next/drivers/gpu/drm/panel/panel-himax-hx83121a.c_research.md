# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-himax-hx83121a.c

Source group: `group-001760-bef327741dfd`
Grouped report: `Docs/researches/groups/group-001760-bef327741dfd_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-himax-hx83121a.c`
- Purpose: multi-panel HX83121A driver supporting optional DSC and dual-DSI topologies.
- Important symbols: `struct himax` holds up to two DSI devices, `panel_desc`, DSC config, bulk supplies, reset/backlight; `panel_desc` separates DSC/non-DSC modes and init sequences; module param `enable_dsc` globally selects DSC path.
- Configuration/data: two descriptors (`boe_ppc357db1_4_desc`, `csot_ppc357db1_4_desc`) share timings and DSC config but differ in init tables. `ppc357db1_4_dsc_cfg` defines DSC 1.1, 800-pixel slice width, 8bpc, 8bpp.
- Dependencies: DRM panel core, DRM DSC helpers (`drm_dsc_pps_payload_pack`, `mipi_dsi_picture_parameter_set_multi`), regulator bulk, DT graph for secondary DSI discovery, optional DCS backlight creation.
- Integration role: more advanced panel abstraction than the other drivers here; it can register a secondary DSI peripheral from graph port 1, attach both links, and switch between compressed and uncompressed mode tables at runtime via module parameter.
- Risks: `enable_dsc` is global, not per-panel/DT, so behavior changes module-wide. `ctx->dsc = *desc->dsc_cfg` assumes every descriptor provides DSC config. `prepare()` enables the backlight, but `unprepare()` does not explicitly disable it. Dual-DSI host discovery/registration is a probe-time failure point.
- Study notes: `to_primary_dsi()` intentionally uses DSI1 for sync on dual-DSI panels. Mode selection in `get_modes()` depends on the module parameter, so ABI-visible connector modes change with module load option.
