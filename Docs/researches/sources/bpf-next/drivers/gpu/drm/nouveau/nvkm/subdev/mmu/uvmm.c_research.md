# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/uvmm.c

Source group: `group-001752-9f26a4227bd3`
Grouped report: `Docs/researches/groups/group-001752-9f26a4227bd3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/uvmm.c`
Purpose/role: user-facing VMM object implementing address-space allocation, map/unmap, PFN operations, sparse/raw managed ranges, and page enumeration. Important symbols: `nvkm_uvmm_search()`, method handlers for `GET/PUT/MAP/UNMAP/PFNMAP/PFNCLR/RAW/PAGE`, raw helpers (`_raw_get/_put/_map/_unmap/_sparse`), `nvkm_uvmm_new()`. Dependencies: client/object core, `core/memory.h`, `nvkm_umem_search()`, VMM internals from `vmm.c`, NVIF `if000c.h`. Risks/study notes: locking and VMA state transitions are subtle; managed/raw modes intentionally restrict operations in client-managed ranges.
