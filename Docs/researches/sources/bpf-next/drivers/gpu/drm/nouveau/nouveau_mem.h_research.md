# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_mem.h

Source group: `group-001735-97a72d979e54`
Grouped report: `Docs/researches/groups/group-001735-97a72d979e54_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_mem.h`
Declares `struct nouveau_mem`, embedding `ttm_resource` plus NVIF memory/VMA handles, and exports the allocation/mapping helpers used by TTM-facing code. Also declares `nouveau_mem_map_fixed()` although its implementation is not visible in this prompt.

Integration role is to define the private TTM resource shape for Nouveau memory managers.

Study note: absence of visible `nouveau_mem_map_fixed()` here means any analysis of fixed-address mappings must stay deferred.
