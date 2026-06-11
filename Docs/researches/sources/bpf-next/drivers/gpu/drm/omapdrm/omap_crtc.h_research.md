# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/omap_crtc.h

Source group: `group-001757-72868dae4e3d`
Grouped report: `Docs/researches/groups/group-001757-72868dae4e3d_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/omap_crtc.h`
Public CRTC interface for the rest of OMAP DRM. It exposes timing/channel accessors, init, pending wait, IRQ entry points, and `omap_crtc_flush()`. Depends only on forward declarations and `u32`; integration role is to decouple higher-level driver code from `omap_crtc.c` internals. Study note: the API surface is intentionally small; most complexity stays private in the C file.
