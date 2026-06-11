# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/gpuobj.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/gpuobj.c`
Purpose: manages GPU object allocations either as standalone instmem-backed objects or suballocations from parent GPU objects, with fast/slow read/write/map paths. Important symbols: `nvkm_gpuobj_new/del/wrap`, `nvkm_gpuobj_ctor`, `nvkm_gpuobj_{acquire,release,rd32,wr32,map}` variants, and memcpy helpers. Dependencies/integration: depends on instmem, memory map helpers, and internal heap suballocation via `nvkm_mm`. Risks/study notes: fast paths rely on `nvkm_kmap()` success; zeroing happens explicitly for suballocations.
