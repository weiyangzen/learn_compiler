# Research: sources/bpf-next/drivers/gpu/drm/verisilicon/vs_plane.c

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_plane.c`
- Purpose: helper layer for format translation and framebuffer DMA-address calculation.
- Important symbols: `drm_format_to_vs_format()` maps DRM fourcc formats into hardware color/swizzle enums; `vs_fb_get_dma_addr()` derives scanout DMA address from GEM DMA object plus source rectangle.
- Dependencies/integration: used by primary plane programming; expects DMA-backed GEM objects and single-plane framebuffer layout.
- Risks/study notes: unsupported formats only emit `pr_warn()` and leave parts of `vs_format` potentially stale from caller perspective; correctness depends on callers only exposing formats from `vs_hwdb`. Address calculation assumes plane 0 only.
