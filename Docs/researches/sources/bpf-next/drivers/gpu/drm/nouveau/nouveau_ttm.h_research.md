# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_ttm.h

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_ttm.h`
Purpose: declares nouveau TTM entry points and resource manager externs. Important symbols: `nouveau_bdev()`, `nouveau_sgdma_create_ttm`, `nouveau_ttm_init/fini`, and SGDMA bind/unbind hooks. Dependencies/integration: lightweight bridge header between BO/TTM code and SGDMA implementation. Risks/study notes: no build-time guards here; callers assume the corresponding TTM plumbing exists.
