# Research: sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_cmdbuf.c

Source group: `group-001637-8db63a203b93`
Grouped report: `Docs/researches/groups/group-001637-8db63a203b93_research.md`

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_cmdbuf.c`
- Purpose: suballocator for DMA-backed command buffers and helpers to map them into GPU IOVA space.
- Important symbols/configuration: suballocator constants `SUBALLOC_SIZE` 512 KiB and `SUBALLOC_GRANULE` 4 KiB; lifecycle `etnaviv_cmdbuf_suballoc_new()/destroy()`, map/unmap, per-buffer alloc/free `etnaviv_cmdbuf_init()/free()`, address helpers `etnaviv_cmdbuf_get_va()/get_pa()`.
- Dependencies: coherent/WC DMA allocation, bitmap region allocator, waitqueue backpressure, IOMMU helpers for suballoc VA mapping.
- Integration role: provides reusable backing storage for both the persistent ring and per-submit command buffers, with stable CPU and GPU addresses.
- Risks: allocation can block up to 10 seconds waiting for space. `order_base_2(ALIGN(size,...))` makes allocations power-of-two granule regions, so fragmentation behavior matters.
- Study notes: `ETNAVIV_SOFTPIN_START_ADDRESS` must exceed the suballoc size; that invariant is enforced with `BUILD_BUG_ON`.
