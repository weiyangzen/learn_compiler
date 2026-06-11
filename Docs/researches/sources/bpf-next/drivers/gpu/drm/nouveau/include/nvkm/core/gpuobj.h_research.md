# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/gpuobj.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/gpuobj.h`
GPU object abstraction sitting on top of `nvkm_memory` and heap management. `struct nvkm_gpuobj` tracks address, size, optional parent heap, MM node, and map pointer; function table covers acquire/release, 32-bit accessors, and VMM mapping. It integrates object-like GPU-resident allocations used by engines/FIFO/RAMHT. Study note: `NVOBJ_FLAG_ZERO_ALLOC` and `NVOBJ_FLAG_HEAP` signal historical allocation modes; exact policy is in implementations not shown here.
