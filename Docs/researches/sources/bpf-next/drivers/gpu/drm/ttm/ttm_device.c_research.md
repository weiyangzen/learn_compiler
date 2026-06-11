# Research: sources/bpf-next/drivers/gpu/drm/ttm/ttm_device.c

Source group: `group-001816-9a60c4ebf8a1`
Grouped report: `Docs/researches/groups/group-001816-9a60c4ebf8a1_research.md`

## `sources/bpf-next/drivers/gpu/drm/ttm/ttm_device.c`
Global and per-device TTM initialization/teardown, swapout orchestration, and DMA-mapping clearing live here. The important state is global `ttm_glob`, `ttm_global_mutex`, debugfs root, dummy read page allocation, and per-device setup in `ttm_device_init()`, `ttm_device_fini()`, `ttm_device_swapout()`, `ttm_global_swapout()`, and `ttm_device_clear_dma_mappings()`. It integrates pool-manager init/fini, TT manager init, BO swapout, and global device list handling; visible risks include shared global lifetime across devices and a likely debug typo in `ttm_device_fini()` where the loop checks `man->lru[0]` each time instead of `man->lru[i]`.
