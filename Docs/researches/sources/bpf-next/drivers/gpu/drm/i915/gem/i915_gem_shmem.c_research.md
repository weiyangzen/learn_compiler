# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_shmem.c

Source group: `group-001673-a5e71f4b8a5f`
Grouped report: `Docs/researches/groups/group-001673-a5e71f4b8a5f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_shmem.c`
Primary system-memory backend for GEM objects using shmem files and scatter-gather lists of folios. Major pieces are SG allocation/free (`shmem_sg_alloc_table()`, `shmem_sg_free_table()`), page acquisition/release (`shmem_get_pages()`, `shmem_put_pages()`), purging/writeback (`shmem_truncate()`, `shmem_shrink()`, `__shmem_writeback()`), direct pre-population writes (`shmem_pwrite()`), and object/region initialization (`shmem_object_init()`, `i915_gem_shmem_setup()`). Dependencies include shmemfs, folio APIs, GTT DMA remapping, bit-17 swizzle handling, THP mount setup, and region creation; this is the default backend for ordinary system-memory GEM BOs and also feeds the phys backend. Risks: reclaim/error handling is intentionally complex, THP behavior is platform-conditional, and pwrite only works before pages are instantiated, returning `-ENODEV` otherwise.
