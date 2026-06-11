# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/memory.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/memory.c`
Purpose: generic NVKM memory lifetime and comptag management plus instmem-backed allocation helper. Important symbols: `nvkm_memory_ctor/ref/unref/new`, `nvkm_memory_tags_get/put`. Dependencies/integration: shared by firmware, gpuobj, FB compression tags, and instmem allocations. Risks/study notes: comptag allocation failure is intentionally non-fatal and represented by an empty `nvkm_tags`, so callers must distinguish “no compression” from hard failure.
