# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bo.c

Source group: `group-001734-1feff5baef4f`
Grouped report: `Docs/researches/groups/group-001734-1feff5baef4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bo.c`
- Purpose: main buffer-object/TTM implementation for Nouveau, covering allocation, placement, pinning, mapping, CPU/GPU sync, migration, IO BAR mapping, and move-engine selection.
- Important symbols/config: `nouveau_bo_alloc/init/new`, `nouveau_bo_pin[_locked]`, `nouveau_bo_map/unmap`, `nouveau_bo_validate`, `nouveau_bo_move_init`, `nouveau_bo_move`, `nouveau_ttm_io_mem_reserve`, `nouveau_ttm_fault_reserve_notify`, and `nouveau_bo_driver`. Page-size and tiling decisions are derived from `tile_mode`, `tile_flags`, MMU kinds, compression capability, and GPU family.
- Dependencies/integration: sits between DRM GEM/TTM and Nouveau memory/VMM/channel/fence layers; uses `nouveau_mem`, `nouveau_vma`, `nouveau_channel`, `nvif_mmu/vmm`, and per-generation move helpers in the `nouveau_bo*.c` files.
- Risks/study notes: many generation branches alter semantics for tiling, compression, BAR mapping, and migration. Watch lifetime rules around `dma_resv`, imported GEMs, `no_share` root GEM ownership, and pre-Tesla tile-region programming. Good study path: allocation/page-size selection, placement/pinning, move path, then IO reserve eviction retry logic.
