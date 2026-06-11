## `sources/bpf-next/mm/debug_vm_pgtable.c`
Purpose: late-init self-test for architecture page-table helper semantics. It allocates a synthetic `mm_struct`/`vm_area_struct`, page-table levels, and backing pages, then validates generic MM expectations with `WARN_ON()` checks.

Important symbols/configuration:
- `struct pgtable_debug_args` centralizes allocated MM state, page-table pointers, PFNs, swap/migration entries, and fixed aligned PFNs for huge/vmap tests.
- Test groups cover `pte_*`, `pmd_*`, `pud_*`, `p4d_*`, `pgd_*`, swap softleaf/exclusive/migration, HugeTLB, THP, and huge-vmap helpers.
- Major feature gates: `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_HAVE_ARCH_TRANSPARENT_HUGEPAGE_PUD`, `CONFIG_HAVE_ARCH_HUGE_VMAP`, `CONFIG_HUGETLB_PAGE`, `CONFIG_MIGRATION`, `CONFIG_ARCH_ENABLE_THP_MIGRATION`, `CONFIG_NUMA_BALANCING`.
- Entry point is `late_initcall(debug_vm_pgtable)`.

Dependencies/integration:
- Heavily depends on arch-defined page-table primitives from `<linux/pgtable.h>` and `<asm/...>` helpers (`set_pte_at`, `pmd_mkhuge`, `pudp_set_access_flags`, `pmdp_huge_get_and_clear_full`, etc.).
- Uses real kernel MM allocation paths (`mm_alloc`, `{p4d,pud,pmd,pte}_alloc`, `alloc_pages`, `alloc_contig_pages`) and memblock iteration via `for_each_mem_range()`.

Risks:
- Semantics are architecture-sensitive; false positives are possible if helpers/documentation drift.
- Cleanup is nontrivial; `destroy_args()` must mirror partial allocations correctly.
- Some tests intentionally depend on page-cache / dcache behavior (`flush_dcache_page()` for ARM64 `PG_arch_1` handling).

Study notes:
- `init_fixed_pfns()` is worth tracing: it searches usable aligned physical ranges to drive huge/vmap tests without touching arbitrary memory.
- Advanced tests are lock-sensitive and run under proper `pte/pmd/pud` or `page_table_lock`.
- Good file to study expected contracts of helper macros across PTE/PMD/PUD levels.

## `sources/bpf-next/mm/dmapool.c`
Purpose: coherent DMA small-block allocator. It obtains coherent DMA pages from `dma_alloc_coherent()`, subdivides them into fixed-size blocks, and manages a global free-list per pool.

Important symbols/configuration:
- `struct dma_pool` tracks page list, free-block list (`next_block`), usage counters, device, geometry (`size`, `allocation`, `boundary`), and sysfs linkage.
- `struct dma_page` is per-coherent-allocation metadata; `struct dma_block` is the in-band free-list node.
- `dma_pool_create_node()` normalizes `size`, `align`, `boundary`, creates the pool, and registers device sysfs state.
- `DMAPOOL_DEBUG` enables poison checking and double-free / bad-DMA validation.

Dependencies/integration:
- Relies on DMA API (`dma_alloc_coherent`, `dma_free_coherent`) and device-managed resource API for `dmam_pool_*`.
- Publishes per-device pool info through `dev->dma_pools` and `DEVICE_ATTR_RO(pools)`.
- Uses `spin_lock_irqsave()` for allocator fast path and `mutex`es for global registration/sysfs serialization.

Risks:
- `pool_initialise_page()` assumes at least one block fits and dereferences `last`; pool creation constraints make that true, but it is an implicit invariant.
- Double-free / invalid free detection is debug-conditional; non-debug mode mostly trusts callers.
- `dma_pool_destroy()` warns but intentionally leaks coherent memory if `nr_active` is nonzero, prioritizing safety over forced teardown.

Study notes:
- Free blocks are tracked globally across pages, not per-page; page lifetime is managed separately by `nr_active` and page list.
- Boundary handling is implemented during subdivision by skipping offsets that would straddle `pool->boundary`.
- Managed wrappers are thin devres adapters over unmanaged pool lifecycle.

## `sources/bpf-next/mm/dmapool_test.c`
Purpose: module-init timing/functional smoke test for `dma_pool`. It creates several pool geometries, repeatedly allocates/frees many blocks, and prints timing.

Important symbols/configuration:
- `pool_parms[]` defines tested `(size, align, boundary)` combinations, including a boundary-constrained non-power-of-two size case.
- `nr_blocks()` scales test pressure from page size and clamps between `1024` and `8192`.
- `dmapool_test_alloc()` exercises repeated `dma_pool_alloc()` / `dma_pool_free()` with rollback on partial failure.
- `module_init(dmapool_checks)` runs the test automatically when loaded.

Dependencies/integration:
- Uses a synthetic `struct device test_dev`, sets DMA ops/mask, registers it, then uses normal `dma_pool_create/destroy`.
- Depends on kernel timing via `ktime_get()` / `ktime_us_delta()` and prints results with `printk`.

Risks:
- It is a benchmark-like module, not a strict verifier: success criteria are mostly allocation completion.
- Global `pool` and `test_dev` make it single-instance/simple, not concurrent or reusable.
- `test_dev.release` is assigned after `device_register()`, which is visible in this snippet and worth double-checking in broader kernel device-lifecycle expectations.

Study notes:
- Useful as a minimal example of DMA pool API setup, especially DMA mask/device registration requirements.
- The `68-byte, 32-byte align, 4096 boundary` case is the most interesting for allocator subdivision behavior.

## `sources/bpf-next/mm/early_ioremap.c`
Purpose: common implementation of temporary early-boot mappings for architectures that need MMIO or physical memory access before full `ioremap()`/vmalloc infrastructure is available.

Important symbols/configuration:
- MMU path tracks fixed mapping slots with `prev_map[]`, `prev_size[]`, `slot_virt[]`.
- Core worker is `__early_ioremap()`, with wrappers `early_ioremap()`, `early_memremap()`, `early_memremap_ro()`, `early_memremap_prot()`.
- `early_ioremap_reset()` flips `after_paging_init`, after which arch hooks `__late_set_fixmap/__late_clear_fixmap` must exist if late use is allowed.
- `early_param("early_ioremap_debug", ...)` enables stack-dumping debug diagnostics.

Dependencies/integration:
- Built around fixmap slots (`FIX_BTMAP_BEGIN`, `NR_FIX_BTMAPS`, `__fix_to_virt`, `__early_set_fixmap`).
- Integrates with boot lifecycle via `late_initcall(check_early_ioremap_leak)`.
- Non-MMU configuration reduces to direct physical-address casts.

Risks:
- Slot exhaustion or mismatched unmap size/address is only detected with warnings; callers must be disciplined.
- Address/size alignment and wraparound checks are explicit because mistakes here would corrupt fixmap state very early in boot.
- Leak detection is post-facto only; lingering `prev_map[]` entries imply boot-time mapping misuse.

Study notes:
- `copy_from_early_mem()` shows the intended chunking pattern across limited fixmap window size.
- The distinction between `IO` and `NORMAL/RO/prot` mappings is entirely pgprot-driven over the same slot allocator.

## `sources/bpf-next/mm/execmem.c`
Purpose: executable-memory allocator for modules/text-patching/JIT-like users, with architecture-provided address ranges and optional ROX cache for reusing executable mappings safely.

Important symbols/configuration:
- Global `execmem_info` describes per-`execmem_type` ranges (`start/end`, alignment, pgprot, flags, fallback ranges).
- `execmem_alloc()`, `execmem_alloc_rw()`, `execmem_free()`, `execmem_is_rox()` are the public core API.
- `CONFIG_ARCH_HAS_EXECMEM_ROX` enables `execmem_cache`, a maple-tree-backed allocator for ROX blocks with delayed free and direct-map invalidation handling.
- `execmem_arch_setup()` is weak and lets architectures supply policy; otherwise default range is `[VMALLOC_START, VMALLOC_END]` with `PAGE_KERNEL_EXEC`.

Dependencies/integration:
- Uses vmalloc/vmap APIs, maple trees, memory permission APIs (`set_memory_nx/rw/rox`), module/KASAN helpers, text-patching support, and workqueues.
- The ROX cache integrates with `find_vm_area()`, `VM_ALLOW_HUGE_VMAP`, and direct-map permission control via `set_direct_map_valid_noflush()`.

Risks:
- Permission transitions are subtle: RW conversion, trapping-insn refill, ROX restore, and delayed frees must stay ordered.
- ROX cache free path can defer reclamation when maple-tree allocations fail; correctness depends on pending-free bookkeeping.
- `execmem_validate()` only checks minimal fields; bad arch-supplied ranges can still cause runtime allocation failures.

Study notes:
- `execmem_cache_populate_alloc()` is the key path: allocate executable area, poison with trap instructions, set ROX, insert into free tree, then suballocate.
- `EXECMEM_MODULE_DATA` is intentionally mapped `PAGE_KERNEL` in `execmem_init_missing()`, unlike executable types.

## `sources/bpf-next/mm/fadvise.c`
Purpose: implementation of `generic_fadvise()` / `vfs_fadvise()` and syscall frontends for POSIX file access pattern advice.

Important symbols/configuration:
- `generic_fadvise()` handles `POSIX_FADV_NORMAL`, `RANDOM`, `SEQUENTIAL`, `WILLNEED`, `NOREUSE`, `DONTNEED`.
- DAX and `noop_backing_dev_info` bypass most behavior and only validate advice values.
- Syscall layer: `ksys_fadvise64_64`, `SYSCALL_DEFINE4(fadvise64_64)`, plus compat / legacy variants under config guards.

Dependencies/integration:
- Adjusts per-file state (`file->f_ra.ra_pages`, `file->f_mode` bits `FMODE_RANDOM` / `FMODE_NOREUSE`).
- Invokes page-cache and writeback helpers: `force_page_cache_readahead`, `filemap_flush_range`, `mapping_try_invalidate`, `invalidate_mapping_pages`, LRU drains.
- Depends on inode sizing and backing-device readahead defaults.

Risks:
- Range math is careful because `len==0` means “to EOF” and overflow must not UB; this code uses unsigned arithmetic explicitly.
- `DONTNEED` intentionally preserves partial end pages in many cases; callers expecting exact discard granularity may be surprised.
- Behavior is advisory only; many modes just tweak heuristics rather than forcing immediate effects.

Study notes:
- Good file for understanding how VFS turns POSIX advice into readahead and page-cache invalidation behavior.
- `FMODE_NOREUSE` is set/cleared here but the actual consumption semantics live elsewhere.

## `sources/bpf-next/mm/fail_page_alloc.c`
Purpose: fault-injection hook for page allocator failures, configurable via boot parameter and optional debugfs.

Important symbols/configuration:
- Static `fail_page_alloc` holds `fault_attr`, `ignore_gfp_highmem`, `ignore_gfp_reclaim`, and `min_order`.
- `should_fail_alloc_page(gfp_t gfp_mask, unsigned int order)` is the exported decision point and is marked with `ALLOW_ERROR_INJECTION(..., TRUE)`.
- Boot param: `fail_page_alloc=...`.
- Debugfs knobs under `CONFIG_FAULT_INJECTION_DEBUG_FS`: `ignore-gfp-wait`, `ignore-gfp-highmem`, `min-order`.

Dependencies/integration:
- Uses generic fault-injection framework (`setup_fault_attr`, `should_fail_ex`, `fault_create_debugfs_attr`).
- Tied directly into page allocation call sites elsewhere via `should_fail_alloc_page()`.

Risks:
- Default filters skip reclaim and highmem cases, so test coverage is intentionally partial unless reconfigured.
- `1 << order` in `should_fail_ex()` weights failure cost by allocation order; very large orders implicitly alter failure accounting.

Study notes:
- This is policy glue, not allocator logic.
- Naming mismatch is visible: debugfs entry `"ignore-gfp-wait"` actually controls `ignore_gfp_reclaim`.

## `sources/bpf-next/mm/failslab.c`
Purpose: slab-allocation fault injection, parallel to page-allocation fault injection but targeted at `kmem_cache` users.

Important symbols/configuration:
- Static `failslab` state: `fault_attr`, `ignore_gfp_reclaim`, `cache_filter`.
- `should_failslab(struct kmem_cache *s, gfp_t gfpflags)` returns `-ENOMEM` or `0`, and is registered with `ALLOW_ERROR_INJECTION(..., ERRNO)`.
- Boot param: `failslab=...`.
- Debugfs knobs: `ignore-gfp-wait`, `cache-filter`.

Dependencies/integration:
- Uses `SLAB_FAILSLAB` cache flag when `cache_filter` is enabled.
- Skips bootstrap cache `kmem_cache` itself.
- Integrates with fault-injection framework and debugfs like `fail_page_alloc.c`.

Risks:
- Like page fault injection, it exempts `__GFP_NOFAIL` and optionally direct-reclaim allocations, so naive tests may not trigger failures where expected.
- Filter-by-cache behavior depends on caches opting into `SLAB_FAILSLAB`.

Study notes:
- Error semantics differ from `should_fail_alloc_page()`: returns errno-style `-ENOMEM`, not boolean.
- Small file, good entry point for kernel fault-injection conventions.

## `sources/bpf-next/mm/filemap.c`
Purpose: core page-cache / buffered I/O / mmap fault implementation for generic filesystems. This is a central MM/VFS integration file covering folio lifecycle, writeback coordination, lookup, read/write paths, and file-backed faults.

Important symbols/configuration:
- Page-cache insertion/removal: `__filemap_add_folio`, `filemap_add_folio`, `__filemap_remove_folio`, `filemap_remove_folio`, batch variants.
- Writeback/error handling: `filemap_fdatawrite*`, `filemap_fdatawait*`, `file_check_and_advance_wb_err`, `__filemap_set_wb_err`.
- Read path: `filemap_read`, `filemap_get_pages`, `filemap_update_page`, `generic_file_read_iter`, readahead helpers.
- Write path: `generic_perform_write`, `generic_file_direct_write`, `__generic_file_write_iter`, `generic_file_write_iter`.
- Fault/mmap path under `CONFIG_MMU`: `filemap_fault`, `filemap_map_pages`, `filemap_page_mkwrite`, `generic_file_vm_ops`.
- Compatibility/syscall-adjacent helpers: `mapping_seek_hole_data`, `filemap_invalidate_inode`, optional `cachestat(2)` support.

Dependencies/integration:
- Deeply integrated with xarray page cache (`i_pages`), folio APIs, writeback, readahead, memcg charging, invalidate locks, mmap fault machinery, shmem/swap exceptional entries, and address_space ops (`read_folio`, `write_begin/end`, `direct_IO`, `release_folio`, etc.).
- Exports a large set of symbols used broadly across filesystems and MM.

Risks:
- Locking is intricate; the top-of-file lock-order comment is essential context.
- Many paths are RCU + speculative-refcount based; removal/addition correctness depends on xarray protocol and folio lifetime rules.
- Fault/read/write paths contain many fallback states (`AOP_TRUNCATED_PAGE`, `-EAGAIN`, async waitqueue, DIO fallback) that are easy to regress.
- Large-folio handling, partial uptodate logic, and mmap fault-around behavior are all subtle and size-sensitive.

Study notes:
- Good study slices:
  - folio wait/wake protocol: `folio_wait_bit_common()` + `wake_page_function()`
  - page-cache lookup/creation: `filemap_get_entry()` and `__filemap_get_folio_mpol()`
  - buffered read path: `filemap_get_pages()` -> `filemap_read()`
  - mmap fault path: `filemap_fault()` + `filemap_map_pages()`
- Exceptional xarray entries matter throughout: shadow entries, shmem swap entries, DAX markers.
- This file is effectively the generic file-backed cache/mmap state machine.

## `sources/bpf-next/mm/folio-compat.c`
Purpose: out-of-line compatibility wrappers from old `struct page *` APIs to folio-native implementations, reducing caller bloat during migration.

Important symbols/configuration:
- Simple wrappers include `unlock_page`, `end_page_writeback`, `wait_on_page_writeback`, `mark_page_accessed`, `set_page_writeback`, `set_page_dirty`, `clear_page_dirty_for_io`, `redirty_page_for_writepage`.
- `add_to_page_cache_lru()` forwards to `filemap_add_folio()`.
- `pagecache_get_page()` wraps `__filemap_get_folio()` and converts the returned folio to the relevant file page.

Dependencies/integration:
- Depends on folio APIs from page cache, writeback, dirtying, and reclaim/migration subsystems.
- Exported symbols preserve older page-based kernel interfaces while implementations move to folios.

Risks:
- Semantic mismatches can hide during migration: callers still think in pages while underlying objects may be multi-page folios.
- `pagecache_get_page()` returns `NULL` on any `ERR_PTR` from `__filemap_get_folio()`, collapsing error detail.

Study notes:
- This file is a migration shim, not new logic.
- Useful for identifying legacy page-based call sites that still need folio conversion.
