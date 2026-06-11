# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/mm.c

Source group: `group-001737-3f28b60cd4b2`
Grouped report: `Docs/researches/groups/group-001737-3f28b60cd4b2_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/mm.c`
- Purpose: in-kernel range allocator for NVKM heaps, maintaining a global node list plus a free-list view over reusable regions.
- Important symbols: `nvkm_mm_head()` and `nvkm_mm_tail()` allocate from the front/back of free regions with heap/type/size/alignment constraints; `nvkm_mm_free()` merges adjacent `NVKM_MM_TYPE_NONE` regions; `nvkm_mm_init()` can append new heap segments and insert `NVKM_MM_TYPE_HOLE` gaps; `nvkm_mm_fini()` checks allocator cleanliness before teardown.
- Dependencies/integration: relies on `struct nvkm_mm`, `struct nvkm_mm_node`, list primitives, `roundup()/rounddown()`, and Linux allocators. Other NVKM subsystems can use it for GPU memory/address-space bookkeeping where block alignment and neighboring allocation type matter.
- Risks/study notes: `align` is turned into `mask = align - 1` without local validation, so callers appear expected to supply a power-of-two nonzero alignment. Region splitting is allocation-failure sensitive (`region_head()/region_tail()` can return `NULL`). Cleanup correctness depends on `type` transitions and dual list membership staying consistent.
