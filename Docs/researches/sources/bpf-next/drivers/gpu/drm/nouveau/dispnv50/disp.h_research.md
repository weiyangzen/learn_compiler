# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/disp.h

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/disp.h`
- Purpose: display-engine shared types and constants.
- Key details: `struct nv50_disp` holds the NVIF display object, core backend, caps object, shared sync BO, and global display mutex; macros carve the sync BO into notifier/semaphore slots (`NV50_DISP_CORE_NTFY`, `NV50_DISP_WNDW_*`, etc.); `struct nv50_dmac` and `struct nv50_outp_atom` describe DMA channels and per-commit encoder changes. Integration role: foundational header for core/head/window/CRC/atomic code. Study note: interlock typing (`NV50_DISP_INTERLOCK_*`) is central to commit ordering.
