# Research: sources/bpf-next/drivers/gpu/drm/tilcdc/tilcdc_panel_legacy.c

Source group: `group-001814-7f134f8ca6a4`
Grouped report: `Docs/researches/groups/group-001814-7f134f8ca6a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/tilcdc/tilcdc_panel_legacy.c`
- Purpose: early-boot compatibility shim that overlays a modern `panel-dpi` style node and copies properties from deprecated `"ti,tilcdc,panel"` DT bindings.
- Important symbols/config: embedded DTBO symbols `__dtbo_tilcdc_panel_legacy_begin/end`, `tilcdc_panel_copy_props()`, and `subsys_initcall(tilcdc_panel_legacy_init)` perform the transformation before driver probe.
- Dependencies/integration: uses OF overlay/changset APIs and requires both a matching tilcdc controller node and legacy panel node to be available.
- Risks/study notes: it mutates the live device tree and removes the old `compatible` property to prevent the legacy driver match; only selected panel-info fields are translated (`invert-pxl-clk`, `sync-edge`), so semantics outside those copied properties are intentionally narrow.
