# Research: sources/bpf-next/drivers/gpu/drm/ttm/tests/ttm_device_test.c

Source group: `group-001816-9a60c4ebf8a1`
Grouped report: `Docs/researches/groups/group-001816-9a60c4ebf8a1_research.md`

## `sources/bpf-next/drivers/gpu/drm/ttm/tests/ttm_device_test.c`
KUnit tests for `ttm_device_init()` / `ttm_device_fini()` and page-pool initialization behavior. The important configuration is the `ttm_device_cases` matrix over `TTM_ALLOCATION_POOL_USE_DMA_ALLOC` and `TTM_ALLOCATION_POOL_USE_DMA32`, plus checks around `sysman`, workqueue creation, global device list membership, VMA-manager dependency, and per-order `ttm_pool_type` setup. It depends on `ttm_kunit_helpers` and `ttm_pool_internal.h`; study notes: it validates public initialization invariants well, but does not probe failure paths like workqueue/global init exhaustion.
