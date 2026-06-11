# Research: sources/bpf-next/drivers/gpu/drm/bridge/lvds-codec.c

Source group: `group-001617-f6e73038ffc3`
Grouped report: `Docs/researches/groups/group-001617-f6e73038ffc3_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/lvds-codec.c`
- Purpose: generic LVDS encoder/decoder wrapper that exposes a DRM bridge around simple power GPIO/regulator control plus an attached panel bridge.
- Important symbols/config: `struct lvds_codec` stores panel bridge, optional `powerdown` GPIO, `vcc` regulator, connector type derived from OF match data, and a single LVDS input bus format.
- Core flow: probe looks up the remote panel, wraps it with `devm_drm_panel_bridge_add_typed()`, optionally parses LVDS `data-mapping` and `pclk-sample`, sets bridge timings, and adds the bridge. Enable/disable only toggles regulator and powerdown GPIO.
- Dependencies/integration: OF graph, panel bridge helper, `drm_of_lvds_get_data_mapping()`, bridge atomic bus-format negotiation through `atomic_get_input_bus_fmts()`.
- Risks: behavior is intentionally thin; if DT lacks `data-mapping`, the driver only warns and leaves legacy behavior. There is no active mode validation or EDID support.
- Study notes: this is infrastructure glue rather than chip programming. It is useful as a contrast with more stateful bridge drivers in this set.
