# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_tv.c

Source group: `group-001807-f5c6b01db87b`
Grouped report: `Docs/researches/groups/group-001807-f5c6b01db87b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_tv.c`
Purpose: analog TV encoder driver exposing a composite connector with NTSC/PAL TV-mode properties, then programming the TVE registers from fixed per-standard tables during atomic enable. Important symbols are `struct tv_mode`, `tv_modes[]`, `sun4i_tv_enable()`, and the connector TV property setup via `drm_mode_create_tv_properties()`.
Dependencies/integration: component-bound encoder on `DRM_MODE_ENCODER_TVDAC`, tied to TCON channel 1 and to engine color-correction hooks. Risks/study notes: only NTSC and PAL are supported; the programming model is table-driven but filled with unexplained constants, and connector detect/hotplug is absent so output selection is policy-driven rather than presence-driven.
