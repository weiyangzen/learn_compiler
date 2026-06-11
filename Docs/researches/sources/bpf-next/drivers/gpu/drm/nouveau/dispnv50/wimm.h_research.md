# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/wimm.h

Source group: `group-001730-3a2a70bee502`
Grouped report: `Docs/researches/groups/group-001730-3a2a70bee502_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/wimm.h`
Header for immediate window channel support. It declares `nv50_wimm_init()` plus the current backend `wimmc37b_init()`. Study note: general windows use this, while overlays additionally have `oimm*` support for older generations.
