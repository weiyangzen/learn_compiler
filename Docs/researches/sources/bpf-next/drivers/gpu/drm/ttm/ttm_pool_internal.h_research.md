# Research: sources/bpf-next/drivers/gpu/drm/ttm/ttm_pool_internal.h

Source group: `group-001816-9a60c4ebf8a1`
Grouped report: `Docs/researches/groups/group-001816-9a60c4ebf8a1_research.md`

## `sources/bpf-next/drivers/gpu/drm/ttm/ttm_pool_internal.h`
Tiny internal helper header that decodes `ttm_pool.alloc_flags`. It defines `ttm_pool_uses_dma_alloc()`, `ttm_pool_uses_dma32()`, and `ttm_pool_beneficial_order()`, with the last implicitly treating the low 8 bits of `alloc_flags` as an order hint. Integration role is narrow but important for allocation policy; study note: that low-byte encoding is an internal contract worth tracking if flags evolve.
