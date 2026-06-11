# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_sgdma.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_sgdma.c`
Purpose: implements TTM scatter-gather TT backend creation/bind/unbind for host-backed BOs. Important symbols: `struct nouveau_sgdma_be`, `nouveau_sgdma_create_ttm`, `nouveau_sgdma_bind/unbind/destroy`. Dependencies/integration: bridges TTM TT objects to nouveau memory objects via `nouveau_mem_host()` and legacy pre-Tesla VMM mapping via `nouveau_mem_map()`. Risks/study notes: the struct layout comment is ABI-relevant inside the driver; `mem` ownership flips on bind/unbind and older families require extra map teardown through `nouveau_mem_fini()`.
