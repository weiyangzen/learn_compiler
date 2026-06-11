# Research: sources/bpf-next/drivers/gpu/drm/bridge/panel.c

Source group: `group-001617-f6e73038ffc3`
Grouped report: `Docs/researches/groups/group-001617-f6e73038ffc3_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/panel.c`
- Purpose: core helper that wraps a `drm_panel` as a `drm_bridge`, and optionally creates a connector for it. This is shared infrastructure rather than hardware-specific driver logic.
- Important symbols/config: `struct panel_bridge` contains bridge, connector, panel, and connector type. Public helpers include `drm_panel_bridge_add*()`, `devm_drm_panel_bridge_add*()`, `drmm_panel_bridge_add()`, `drm_panel_bridge_remove()`, and `drm_panel_bridge_connector()`.
- Core flow: attach optionally creates a connector; atomic pre-enable/enable/disable/post-disable forward to `drm_panel_prepare/enable/disable/unprepare`, with self-refresh checks to avoid redundant panel sequencing. Debugfs is forwarded if the panel implements it.
- Dependencies/integration: DRM atomic helpers, panel API, managed-resource helpers (`devres`, `drmm_add_action_or_reset`), OF helpers for converting a panel endpoint to a bridge.
- Risks: connector cleanup relies on manual checks because allocation lifetime is not fully DRM-managed in all paths; deprecated typed variants still exist for panels lacking connector types.
- Study notes: this file explains why many drivers in this group call `devm_drm_panel_bridge_add()` or `devm_drm_of_get_bridge()`. It is central bridge/panel glue.
