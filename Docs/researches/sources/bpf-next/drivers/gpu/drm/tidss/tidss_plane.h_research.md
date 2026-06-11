# Research: sources/bpf-next/drivers/gpu/drm/tidss/tidss_plane.h

Source group: `group-001814-7f134f8ca6a4`
Grouped report: `Docs/researches/groups/group-001814-7f134f8ca6a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_plane.h`
- Purpose: plane-private type declaration and helper prototypes.
- Important symbols/config: `struct tidss_plane` only adds `hw_plane_id` to `struct drm_plane`; `to_tidss_plane()` is the standard cast helper.
- Dependencies/integration: used by KMS creation and IRQ error reporting.
- Risks/study notes: the plane object is intentionally thin because most hardware state lives in DISPC programming.
