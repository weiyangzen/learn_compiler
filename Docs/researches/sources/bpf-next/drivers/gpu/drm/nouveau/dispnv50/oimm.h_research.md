# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/oimm.h

Source group: `group-001730-3a2a70bee502`
Grouped report: `Docs/researches/groups/group-001730-3a2a70bee502_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/oimm.h`
Header for overlay-immediate channel construction. It declares the generic `nv50_oimm_init()` selector and the concrete `oimm507b_init()` backend. Study note: it parallels `wimm.h`, but for overlay planes rather than general windows.
