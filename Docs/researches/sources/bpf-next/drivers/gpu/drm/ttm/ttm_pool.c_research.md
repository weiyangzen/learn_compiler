# Research: sources/bpf-next/drivers/gpu/drm/ttm/ttm_pool.c

Source group: `group-001816-9a60c4ebf8a1`
Grouped report: `Docs/researches/groups/group-001816-9a60c4ebf8a1_research.md`

## `sources/bpf-next/drivers/gpu/drm/ttm/ttm_pool.c`
Large implementation of page pooling, DMA-coherent page handling, caching transitions, backup/restore, shrinker integration, and debugfs accounting. Important symbols include the internal state structs `ttm_pool_dma`, `ttm_pool_alloc_state`, and `ttm_pool_tt_restore`; global knobs like `page_pool_size`, per-node limits/accounting, global pool arrays, and the main APIs `ttm_pool_alloc()`, `ttm_pool_restore_and_alloc()`, `ttm_pool_free()`, `ttm_pool_backup()`, `ttm_pool_drop_backed_up()`, `ttm_pool_init()`, `ttm_pool_fini()`, and `ttm_pool_mgr_init()/fini()`. It integrates deeply with DMA mapping, x86 page-attribute changes, shmem backup, list_lru/shrinkers, TT objects, and debugfs; the main study risk is the intricate partial-backup/partial-restore state machine plus overloaded `page->private` usage for order or DMA metadata.
