# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/dma.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/dma.h`
Defines DMA engine objects and DMA objects. `struct nvkm_dmaobj` exposes target/access/start/limit over a base object; `struct nvkm_dma` is the engine wrapper; `nvkm_dmaobj_search()` resolves objects from a client. Integration role is DMA context object support for channels and memory mappings. Risk is user-facing address-range correctness because these objects encode access windows.
