# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_lvds.c

Source group: `group-001807-f5c6b01db87b`
Grouped report: `Docs/researches/groups/group-001807-f5c6b01db87b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_lvds.c`
Purpose: small LVDS output wrapper that discovers a panel/bridge on TCON channel 0, creates a DRM encoder/connector, and sequences panel prepare/enable around encoder enable/disable. Key symbols are `sun4i_lvds_init()`, `sun4i_lvds_get_modes()`, and the connector/encoder helper tables.
Dependencies/integration: called from TCON bind when the DT remote node on output port 1 looks like `"panel-lvds"`; it relies on DRM panel or bridge discovery rather than direct timing programming. Risks/study notes: if discovery fails it silently disables LVDS output; connector creation happens only for panel-backed paths, while bridge-only paths attach without a local connector.
