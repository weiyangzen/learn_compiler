# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_ttm.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_ttm.c`
Purpose: initializes and tears down nouveau’s TTM memory managers for host, VRAM, and GART/TT placements across multiple GPU generations. Important symbols: manager callbacks (`nouveau_vram_manager`, `nouveau_gart_manager`, `nv04_gart_manager`), `nouveau_ttm_init_*`, and top-level `nouveau_ttm_init/fini`. Dependencies/integration: uses NVIF MMU type discovery, TTM device/resource manager APIs, BAR1 WC mappings, AGP detection, and nouveau memory allocators. Risks/study notes: behavior forks heavily by GPU family and AGP presence; teardown ordering matters because WC mappings and TTM managers are installed independently.
