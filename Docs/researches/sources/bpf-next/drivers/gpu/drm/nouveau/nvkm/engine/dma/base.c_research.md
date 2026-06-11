# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/base.c

Source group: `group-001739-c9f78fd59f64`
Grouped report: `Docs/researches/groups/group-001739-c9f78fd59f64_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/base.c`
Core DMA-engine registration: exposes three generic NV DMA classes, routes object creation through `dma->func->class_new`, and wires the engine into both device-oclass and FIFO sclass enumeration. `nvkm_dma_new_()` allocates the engine wrapper and calls `nvkm_engine_ctor()`. Dependencies are client/FIFO core and NVIF class IDs; integration role is the small dispatch layer shared by all DMA engines. Risk is low; errors usually come from generation-specific `class_new` callbacks rather than this file.
