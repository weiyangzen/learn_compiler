# Research: sources/bpf-next/drivers/gpu/drm/drm_prime.c

Source group: `group-001636-8f58b2d95908`
Grouped report: `Docs/researches/groups/group-001636-8f58b2d95908_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_prime.c`
- Purpose: DRM PRIME/GEM dma-buf interop core. It implements fd↔handle import/export, per-file de-duplication caches, generic GEM dma-buf ops, and helper glue for map/mmap/vmap/import/export paths.
- Important symbols: `drm_prime_add_buf_handle()` / lookup/remove maintain two rbtrees in `drm_prime_file_private` keyed by `dma_buf *` and handle; `drm_gem_prime_fd_to_handle()` and `drm_gem_prime_handle_to_dmabuf()/..._fd()` are the main userspace-facing helpers; `drm_gem_prime_dmabuf_ops` wires attach/detach/map/unmap/mmap/vmap/release; `drm_gem_prime_import_dev()` and `drm_prime_gem_destroy()` define import lifetime rules.
- Dependencies/integration/risks: depends on dma-buf, GEM, reservation locks, sg_table helpers, and driver hooks such as `gem_prime_import`, `gem_prime_import_sg_table`, `get_sg_table`, `pin/unpin`, `mmap`. Locking and refcounting are central study points: `prime.lock`, `object_name_lock`, `dma_buf_get/put`, `drm_gem_object_get/put`, and self-import short-circuiting. Risk areas are cache coherence with handle close paths, reliance on weak cache entries, and permanent pinning behavior for helper-based import/export.
