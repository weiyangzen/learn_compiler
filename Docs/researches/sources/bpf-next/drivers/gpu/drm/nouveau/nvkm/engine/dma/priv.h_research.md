# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/priv.h

Source group: `group-001739-c9f78fd59f64`
Grouped report: `Docs/researches/groups/group-001739-c9f78fd59f64_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/priv.h`
Private DMA-engine header defining `struct nvkm_dma_func` and `struct nvkm_dmaobj_func`, plus the engine constructor prototype. It establishes the split between engine-level class creation and object-level GPU-object binding. Dependencies are the public DMA engine header. Study note: this file is the contract to read before comparing `usernv04.c` vs `usergv100.c`.
