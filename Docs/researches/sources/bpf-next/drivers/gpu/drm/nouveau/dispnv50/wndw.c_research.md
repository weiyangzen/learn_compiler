# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/wndw.c

Source group: `group-001730-3a2a70bee502`
Grouped report: `Docs/researches/groups/group-001730-3a2a70bee502_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/wndw.c`
Core plane/window state machine for NV50 display. It handles CTXDMA caching (`nv50_wndw_ctxdma_*`), notifier/semaphore/LUT/image flush sequencing, atomic check/prepare/cleanup, color-management translation, format/modifier support, panic scanout access, and generic plane object construction in `nv50_wndw_new_()` / `nv50_wndw_new()`. Dependencies span DRM atomic helpers, Nouveau BO/GEM/pinning, LUT helpers, tiling math, per-generation `nv50_wndw_func`, and immediate-channel backends; key risks are many implicit contracts in `nv50_wndw_atom`, frequent class-specific assumptions (e.g. Blackwell “no CTXDMAs”), and intricate enable/clear ordering where a wrong interlock or `set.mask` transition can break flips or color updates.
