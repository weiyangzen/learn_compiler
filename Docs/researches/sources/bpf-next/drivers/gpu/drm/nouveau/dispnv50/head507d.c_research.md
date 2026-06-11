# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/head507d.c

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/head507d.c`
- Purpose: baseline head programming for older EVO classes: mode timing, viewport, base/overlay usage bounds, core surface, cursor, OLUT, dither, and procamp.
- Important symbols/config: `head507d_core_calc()` synthesizes a dummy/core surface whenever base, overlay, or cursor need one; `head507d_olut()` only accepts 256-entry LUTs and chooses LORES vs HIRES by base cpp; `head507d_mode()` translates DRM mode timing into hardware raster fields. Dependencies: `push507c`, `cl507d`, shared `disp->core->chan`. Risk/study note: there is a suspicious duplicated `NVVAL(..., PITCH, ...)` use in `HEAD_SET_STORAGE`; visible code suggests packed bitfield construction is delicate.
