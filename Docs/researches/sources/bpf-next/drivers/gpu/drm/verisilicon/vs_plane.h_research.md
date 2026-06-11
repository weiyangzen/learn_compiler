# Research: sources/bpf-next/drivers/gpu/drm/verisilicon/vs_plane.h

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_plane.h`
- Purpose: public plane-format definitions and helper declarations.
- Important symbols: packed geometry macros `VSDC_MAKE_PLANE_SIZE/POS`, `enum vs_color_format`, `enum vs_swizzle`, `struct vs_format`, `drm_format_to_vs_format()`, `vs_fb_get_dma_addr()`, `vs_primary_plane_init()`.
- Integration role: shared by primary-plane code and helper logic.
- Risks/study notes: enum contains many YUV/indexed modes not yet wired up in `drm_format_to_vs_format()`.
