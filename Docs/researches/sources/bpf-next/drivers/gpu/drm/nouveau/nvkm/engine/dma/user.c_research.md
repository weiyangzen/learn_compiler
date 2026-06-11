# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/user.c

Source group: `group-001739-c9f78fd59f64`
Grouped report: `Docs/researches/groups/group-001739-c9f78fd59f64_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/user.c`
Shared DMA object userspace plumbing: `nvkm_dmaobj_ctor()` unpacks `nv_dma_v0`, validates `start <= limit`, translates NVIF target/access enums into internal memory target/access constants, and installs object ops including `bind`. It also provides `nvkm_dmaobj_search()` for handle lookup from clients. Dependencies include client/object/gpuobj/fb core and NVIF unpack helpers. Risks: ABI validation and enum translation are centralized here, so mistakes propagate to every generation-specific DMA object implementation.
