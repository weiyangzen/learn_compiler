# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/wndw.h

Source group: `group-001730-3a2a70bee502`
Grouped report: `Docs/researches/groups/group-001730-3a2a70bee502_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/wndw.h`
Central type/ABI definition for display windows. `struct nv50_wndw` holds plane state, LUT storage, main/immediate DMAC channels, notifier/semaphore offsets, and CTXDMA cache; `struct nv50_wndw_func` and `struct nv50_wimm_func` define the per-generation operation tables used throughout `wndw.c`. Integration role is the contract between generic atomic code and hardware backends; risk is broad surface area with many optional callbacks, so missing initialization can become NULL-function bugs if callers assume capability.
