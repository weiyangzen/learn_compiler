# Research: sources/bpf-next/drivers/gpu/drm/armada/armada_gem.c

Source group: `group-001611-7827dee3f1a2`
Grouped report: `Docs/researches/groups/group-001611-7827dee3f1a2_research.md`

## `sources/bpf-next/drivers/gpu/drm/armada/armada_gem.c`
Implements Armada GEM memory management, mmap faulting, dumb buffers, private ioctls, and dma-buf PRIME import/export. Core symbols are `armada_gem_linear_back()`, `armada_gem_dumb_create()`, `armada_gem_create_ioctl()`, `armada_gem_pwrite_ioctl()`, `armada_gem_prime_map_dma_buf()`, and `armada_gem_map_import()`. Integration spans the linear reserved-memory allocator, page-backed small objects, shmem-backed GEM, and PRIME; risks are the mixed backing models, imported-buffer restriction to a single contiguous DMA segment, and manual CPU mapping assumptions for cursor/pwrite paths.
