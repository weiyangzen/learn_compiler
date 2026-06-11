# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/overlay.c

Source group: `group-001728-e6337461de2d`
Grouped report: `Docs/researches/groups/group-001728-e6337461de2d_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/overlay.c`
- Purpose: Legacy overlay plane support for NV04/NV10-class hardware, including update/disable paths, per-generation programming, and color/CSC-style user properties.
- Important symbols/configuration: `struct nouveau_plane`, supported `formats[]`, NV10 path `nv10_update_plane()`/`nv10_set_params()`, NV04 path `nv04_update_plane()`, init entrypoints `nv10_overlay_init()`, `nv04_overlay_init()`, `nouveau_overlay_init()`.
- Dependencies/integration: Uses DRM universal planes, pins framebuffer BOs into VRAM, programs PVIDEO registers from `nvreg.h`, and exposes legacy color properties like colorkey/brightness/hue/saturation.
- Risks: Old non-atomic plane hooks, direct BO pin/unpin, no sophisticated synchronization, and generation-split scaling logic. Format support is narrow and validation is manual.
- Study notes: The file cleanly separates NV04 and NV10+ overlay hardware. Follow `verify_scaling()` first, then the per-generation register programming sequences.
