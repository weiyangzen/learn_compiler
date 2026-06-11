# Research: sources/bpf-next/drivers/gpu/drm/bridge/imx/imx-legacy-bridge.c

Source group: `group-001615-2219647882ab`
Grouped report: `Docs/researches/groups/group-001615-2219647882ab_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/imx/imx-legacy-bridge.c`
- Purpose: compatibility bridge for old i.MX DT bindings that describe fixed display timings instead of a real panel/bridge.
- Important symbols/config: `struct imx_legacy_bridge` stores one fixed mode and bus flags; `devm_imx_drm_legacy_bridge()` reads them with `of_get_drm_display_mode()` and registers a `DRM_BRIDGE_OP_MODES` bridge.
- Dependencies/integration: exported helper API for other i.MX DRM code; no hardware control, only mode advertisement.
- Risks/study notes: explicitly legacy-only; attach rejects connector creation and there is no EDID or runtime configurability.
