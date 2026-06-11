# Research: sources/bpf-next/drivers/gpu/drm/imx/dc/dc-kms.h

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dc/dc-kms.h`
- Purpose: KMS-facing internal type definitions for CRTCs and planes.
- Important symbols: `DC_CRTC_IRQS`, `struct dc_crtc_irq`, `struct dc_crtc`, `struct dc_plane`.
- Dependencies: DRM CRTC/plane/vblank headers plus internal DE/FU/PE headers.
- Integration role: shared structural contract between CRTC, plane, and driver glue code.
- Risks: comments document the intended safety/content-stream architecture; code elsewhere depends on these pointers being populated during bind/post-bind.
- Study notes: the CRTC model caches one pending vblank event and four completion objects for hardware sequencing.
