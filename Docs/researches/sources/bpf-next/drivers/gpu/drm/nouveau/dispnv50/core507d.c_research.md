# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/core507d.c

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/core507d.c`
- Purpose: baseline implementation for legacy core DMA channel behavior: update submission, notifier polling/init, capability reads, channel init, and allocation.
- Important symbols/config: `core507d_update()` emits `SET_NOTIFIER_CONTROL` and `UPDATE`; `core507d_caps_init()` uses `NV50_DISP_CORE_NTFY` in the shared sync BO; `core507d_new_()` allocates `struct nv50_core` then calls `nv50_dmac_create()`. Dependencies include `push507c`, `cl507d`, `nouveau_bo`, and `head507d`/output func tables. Risk/study note: notifier timeout paths log but `core507d_caps_init()` still returns `0`, so missing caps completion is not fatal here.
