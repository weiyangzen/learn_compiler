# Research: sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_plane.c

Source group: `group-001799-528ca70de204`
Grouped report: `Docs/researches/groups/group-001799-528ca70de204_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_plane.c`
- Purpose: DRM plane implementation plus a software-only allocator for the DU’s limited hardware planes, format programming, scanout setup, and per-plane atomic properties.
- Important symbols/configuration: `rcar_du_atomic_check_planes()` computes group-local free hardware planes from atomic state and reallocates as needed; `__rcar_du_plane_setup()` programs format, geometry, scanout, and VSP-source-specific routing; `rcar_du_plane_reset()` initializes private state with `hwindex = -1`, memory source, and disabled colorkey.
- Dependencies/integration: relies on format metadata from `rcar_du_kms.c`, group restart/routing hooks, CRTC/group state, and DRM atomic helpers/properties.
- Risks: allocator serializes updates by locking all planes in affected groups, which is correct but expensive; some source changes require group restart because hardware latches only under reset; direct scanout rules for interlaced/32bpp/NV12-like formats encode undocumented hardware quirks.
- Study notes: this is the most hardware-specific Renesas file after the CRTC path. Focus on allocator logic first, then on `rcar_du_plane_setup_scanout()` for ABI-visible layout constraints.
