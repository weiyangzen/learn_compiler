# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_drv.h

Source group: `group-001806-cbd446e31859`
Grouped report: `Docs/researches/groups/group-001806-cbd446e31859_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_drv.h`
- Purpose: container for top-level driver private state.
- Important symbols: `struct sun4i_drv` with `engine_list`, `frontend_list`, and `tcon_list`.
- Dependencies: Linux list API.
- Integration role: attached to `drm->dev_private`; subcomponents register themselves into these lists during component bind.
- Risks: minimal, but list population order matters for helper lookups such as backend-to-frontend association.
- Study notes: this file shows the master driver’s private state is intentionally light; most hardware state lives in component-specific structs.
