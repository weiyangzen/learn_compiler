# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/wimm.c

Source group: `group-001730-3a2a70bee502`
Grouped report: `Docs/researches/groups/group-001730-3a2a70bee502_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/wimm.c`
Selector for modern “window immediate” DMA channels. `nv50_wimm_init()` probes `GB202/GA102/TU102/GV100` immediate-window classes and delegates to `wimmc37b_init()`. Integration role: attaches an immediate-update side channel to primary/overlay/cursor windows after normal window creation; risk is no legacy fallback outside the listed modern classes.
