# Research: sources/bpf-next/drivers/gpu/drm/tidss/tidss_plane.c

Source group: `group-001814-7f134f8ca6a4`
Grouped report: `Docs/researches/groups/group-001814-7f134f8ca6a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_plane.c`
- Purpose: DRM plane object implementation for TIDSS planes.
- Important symbols/config: atomic check enforces chroma-subsampling alignment, integer source sizes, visibility semantics, and delegates hardware-specific validation to `dispc_plane_check()`; update/enable/disable map directly to `dispc_plane_setup()`/`dispc_plane_enable()`.
- Dependencies/integration: `tidss_plane_create()` configures zpos, color encoding/range properties, alpha, and blend-mode properties based on generic capabilities rather than per-plane tables.
- Risks/study notes: primary and overlay planes share most logic; format change does not itself force modeset here, unlike tilcdc; property exposure is broader than some hardware combinations may support, so `dispc_plane_check()` remains the real guardrail.
