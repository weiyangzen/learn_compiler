# Research: sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_plane.h

Source group: `group-001799-528ca70de204`
Grouped report: `Docs/researches/groups/group-001799-528ca70de204_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_plane.h`
- Purpose: DU plane object/private state definitions and helper declarations.
- Important symbols/configuration: defines hardware-vs-KMS plane counts, `enum rcar_du_plane_source`, `struct rcar_du_plane`, and `struct rcar_du_plane_state` with format pointer, hardware plane index, source, and colorkey.
- Dependencies/integration: shared between plane allocator/setup code and KMS/CRTC callers.
- Risks: `hwindex` uses `-1` sentinel in an `int`, so callers must handle signed semantics carefully when building masks.
- Study notes: read this before `rcar_du_plane.c` to keep straight the distinction between KMS planes, hardware planes, and live VSP-fed sources.
