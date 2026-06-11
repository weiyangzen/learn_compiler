# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_dmabuf.c

Source group: `group-001671-6527be1a86d5`
Grouped report: `Docs/researches/groups/group-001671-6527be1a86d5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_dmabuf.c`
Purpose: dma-buf export/import support for i915 GEM objects, including attachment mapping, mmap/vmap, CPU access transitions, migration to system memory on attach, and imported-object page management. Important symbols are the dma-buf ops table, `i915_gem_prime_export()`, `i915_gem_prime_import()`, `i915_gem_map_dma_buf()`, `i915_gem_begin_cpu_access()/end_cpu_access()`, and the imported-object `get_pages/put_pages` ops; dependencies include dma-buf, dma-resv, GEM object locking/migration, scatterlist helpers, and platform cache coherency checks. Integration role is cross-device/shared-buffer interop; risks are coherency correctness, the heavy `wbinvd_on_all_cpus()` fallback for some imported buffers, migration requirements before attachment, and the distinction between importing one of i915’s own dma-bufs vs a foreign exporter.
