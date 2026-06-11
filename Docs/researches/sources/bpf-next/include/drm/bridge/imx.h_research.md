# Research: sources/bpf-next/include/drm/bridge/imx.h

Source group: `group-003715-d7326e44f6c5`
Grouped report: `Docs/researches/groups/group-003715-d7326e44f6c5_research.md`

## `sources/bpf-next/include/drm/bridge/imx.h`
- Purpose: minimal i.MX DRM bridge helper declaration.
- Important symbols: single API `devm_imx_drm_legacy_bridge()` that resolves a legacy bridge from device tree node plus `type`.
- Dependencies/integration: integrates Linux device/devicetree with DRM bridge objects and devm-managed lifetime.
- Risks: `type` is an unscoped integer here; callers must know the accepted values from elsewhere.
- Study notes: this header is just an adapter seam; all behavior lives in implementation and in the meaning of the `type` enum outside this file.
