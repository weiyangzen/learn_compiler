# Research: sources/bpf-next/drivers/gpu/drm/drm_cache.c

Source group: `group-001627-98ed060ed774`
Grouped report: `Docs/researches/groups/group-001627-98ed060ed774_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_cache.c`
- Purpose: low-level cache-flush and write-combined memcpy helpers, plus a helper deciding when DRM code should prefer SWIOTLB/coherent DMA allocation paths.
- Important symbols/configuration: `drm_clflush_pages()`, `drm_clflush_sg()`, `drm_clflush_virt_range()` implement arch-specific cache invalidation; x86 uses `clflushopt` or `wbinvd_on_all_cpus()`, powerpc uses `flush_dcache_range()`, other arches warn unsupported; `drm_need_swiotlb()` forces true for Xen PV or encrypted memory and otherwise compares top I/O memory against `dma_bits`.
- WC copy path: `memcpy_fallback()` handles normal RAM and I/O memory combinations via `iosys_map`; x86 has `has_movntdqa` static key, `__memcpy_ntdqa()`, `drm_memcpy_from_wc()`, and `drm_memcpy_init_early()` to enable SSE4.1 non-temporal reads outside hypervisors.
- Dependencies/integration role: depends on arch CPU feature probes, highmem mapping, FPU save/restore, I/O memory accessors, `iosys_map`, Xen, and confidential-computing platform flags. This is shared infrastructure for DRM memory movement and cache coherency.
- Risks/study notes: the fast WC path requires sleepable context and 16-byte alignment or it falls back; barrier placement around `clflushopt` is semantically important; unsupported arches largely devolve to warnings; the I/O-to-I/O copy fallback uses a fixed 128-byte stack bounce buffer, optimized for simplicity rather than tuning.
