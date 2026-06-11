## `sources/bpf-next/mm/percpu.c`
- Purpose: core per-CPU allocator for static, reserved, and dynamic percpu regions. It manages `pcpu_chunk` objects split into per-CPU units, with bitmap-based suballocation and lazy page population/depopulation.
- Important symbols/config: global allocator geometry (`pcpu_unit_pages`, `pcpu_unit_size`, `pcpu_nr_units`, `pcpu_atom_size`), chunk lists/slots (`pcpu_chunk_lists`, `pcpu_free_slot`, `pcpu_sidelined_slot`, `pcpu_to_depopulate_slot`), first/reserved chunks (`pcpu_first_chunk`, `pcpu_reserved_chunk`), and backend selection via `#include "percpu-km.c"` vs `percpu-vm.c` under `CONFIG_NEED_PER_CPU_KM`.
- Allocation path: `pcpu_alloc_noprof()` normalizes size/alignment, optionally charges memcg, searches chunk slots via metadata hints (`pcpu_find_block_fit()`), allocates with `pcpu_alloc_area()`, then populates backing pages if needed. Free path is `free_percpu()` + `pcpu_free_area()`. Hints are maintained in `pcpu_block_md` via `pcpu_block_update_*()` and `pcpu_chunk_refresh_hint()`.
- Integration role: boot-time setup flows through `pcpu_setup_first_chunk()` and, on SMP, helper builders such as `pcpu_build_alloc_info()`, `pcpu_embed_first_chunk()`, and `pcpu_page_first_chunk()`. Runtime balancing is asynchronous through `pcpu_balance_workfn()` to keep enough populated free pages for atomic allocations and reclaim empty chunks/pages.
- Dependencies: heavy interaction with memblock, vmalloc, page metadata, TLB/cache flush helpers, memcg/object-cgroup hooks, tracepoints, kmemleak, and architecture-specific address translation macros (`__addr_to_pcpu_ptr`, `__pcpu_ptr_to_addr`).
- Risks/study notes: correctness depends on subtle bitmap hint invariants, slot ordering, and lock discipline (`pcpu_lock` vs `pcpu_alloc_mutex`). Atomic allocations can fail if not enough populated space exists; balancing logic tries to compensate. Memcg/accounting paths are conditional and easy to miss when tracing behavior. The first-chunk setup code is also ABI-relevant for percpu address layout and module/static percpu reachability.

## `sources/bpf-next/mm/pgalloc-track.h`
- Purpose: thin tracked wrappers around page-table allocation helpers that report which upper page-table levels were newly allocated.
- Important symbols/config: `p4d_alloc_track()`, `pud_alloc_track()`, `pmd_alloc_track()`, and `pte_alloc_kernel_track()`. They OR bits like `PGTBL_PGD_MODIFIED`, `PGTBL_P4D_MODIFIED`, `PGTBL_PUD_MODIFIED`, `PGTBL_PMD_MODIFIED` into `pgtbl_mod_mask`.
- Dependencies: only active under `CONFIG_MMU` for upper levels; relies on low-level allocators like `__p4d_alloc()`, `__pud_alloc()`, `__pmd_alloc()`, `__pte_alloc_kernel()` and offset helpers.
- Integration role: lets callers perform page-table creation while preserving a compact “which levels changed” summary, useful for later synchronization or architecture-specific follow-up.
- Risks/study notes: the macro `pte_alloc_kernel_track()` embeds side effects in a ternary expression, so call sites need to treat it as an expression, not a simple function. This file is small but semantically important for callers that must know whether a walk mutated the page-table tree.

## `sources/bpf-next/mm/pgtable-generic.c`
- Purpose: generic implementations of page-table operations used when an architecture does not override them.
- Important symbols/config: bad-entry scrubbers (`pgd_clear_bad()`, `p4d_clear_bad()`, `pud_clear_bad()`, `pmd_clear_bad()`), generic access/young/clear-flush helpers for PTEs and THP PMDs, THP pgtable deposit/withdraw helpers, `pte_free_defer()`, lockless PTE mapping helpers (`__pte_offset_map()`, `pte_offset_map_*()`), and async kernel pgtable freeing under `CONFIG_ASYNC_KERNEL_PGTABLE_FREE`.
- Dependencies: MMU/TLB APIs, THP configuration (`CONFIG_TRANSPARENT_HUGEPAGE`), RCU, page table lock helpers, and IOMMU invalidation for deferred kernel page-table free.
- Integration role: provides fallback semantics for architecture hooks expected by fault, reclaim, THP, and page-table walking code. `pte_offset_map_lock()` and related functions are core concurrency primitives for stable PTE access.
- Risks/study notes: the lockless mapping helpers depend on precise RCU/interrupt/TLB ordering; the comments around `pte_offset_map_lock()` are essential reading. THP paths have many `#ifndef __HAVE_ARCH_*` fallbacks, so behavior can differ significantly across architectures.

## `sources/bpf-next/mm/process_vm_access.c`
- Purpose: implementation of `process_vm_readv` and `process_vm_writev`, enabling cross-process bulk memory copy via iovecs.
- Important symbols/config: `process_vm_rw_pages()` performs per-page iterator copies; `process_vm_rw_single_vec()` pins remote pages with `pin_user_pages_remote()` and copies them; `process_vm_rw_core()` resolves the target task/mm and iterates remote iovecs; `process_vm_rw()` validates/imports user iovecs before dispatching to the core.
- Dependencies: ptrace-style permission checking via `mm_access(..., PTRACE_MODE_ATTACH_REALCREDS)`, GUP/pinning APIs, `iov_iter`, task/mm lifetime helpers, compat-iovec handling.
- Integration role: syscall boundary layer around remote page pinning and local iterator copy; it bridges VFS-style iovec parsing with mm/GUP mechanics.
- Risks/study notes: partial success is intentional; if some data copied before an error, the syscall returns bytes copied instead of the error. The code bounds temporary `struct page *` storage to at most two kmalloc pages for reliability. The `task` parameter in `process_vm_rw_single_vec()` is unused in this snippet, which is worth noting when tracing call flow.

## `sources/bpf-next/mm/ptdump.c`
- Purpose: generic kernel page-table dump walker and W+X checker plumbing.
- Important symbols/config: per-level callbacks (`ptdump_pgd_entry()` through `ptdump_pte_entry()`), hole handler `ptdump_hole()`, walker ops `ptdump_ops`, public traversal entry `ptdump_walk_pgd()`, and debugfs exposure of `check_wx_pages`.
- Dependencies: `mm_walk`/pagewalk framework, `struct ptdump_state` callback table, debugfs, KASAN early-shadow symbols, and memory hotplug guards (`get_online_mems()`).
- Integration role: reusable traversal backend for architecture-specific page-table dump formatting and W^X validation. It short-circuits KASAN shadow regions to avoid extremely expensive lower-level walks.
- Risks/study notes: semantics are largely delegated to `ptdump_state` callbacks, so understanding actual output/protection interpretation requires the consumer. `ptdump_walk_pgd()` takes `mmap_write_lock(mm)`, which is notable for a read-like inspection path.

## `sources/bpf-next/mm/readahead.c`
- Purpose: address_space-level file readahead policy and execution, including synchronous, asynchronous, forced, and expandable readahead windows.
- Important symbols/config: `file_ra_state_init()`, `page_cache_ra_unbounded()`, `do_page_cache_ra()`, `force_page_cache_ra()`, `page_cache_sync_ra()`, `page_cache_async_ra()`, `page_cache_ra_order()`, `readahead_expand()`, plus sizing heuristics `get_init_ra_size()` / `get_next_ra_size()`.
- Dependencies: page cache/xarray operations, folio allocation and insertion, filesystem `a_ops->readahead` / `->read_folio`, blk plugging, PSI memstall accounting, backing-device IO size hints, `fadvise` syscall path.
- Integration role: central policy engine between page-cache misses / `PG_readahead` triggers and filesystem read submission. It also manages large-folio-aware readahead via `ra->order`.
- Risks/study notes: comments explicitly note inconsistencies in async-tail calculation when the actual start differs from the accessed page. Large-folio readahead can fall back to base-page logic on allocation/cache conflicts. This file is policy-heavy: studying state transitions in `struct file_ra_state` is more important than memorizing individual helpers.

## `sources/bpf-next/mm/rmap.c`
- Purpose: reverse-mapping core for anonymous and file-backed memory, plus unmap/migration/write-protect/cleaning operations built on top of rmap walks.
- Important symbols/config: anon-vma lifecycle (`anon_vma_alloc/free`, `__anon_vma_prepare()`, `anon_vma_clone()`, `anon_vma_fork()`, `unlink_anon_vmas()`), rmap walking (`rmap_walk()`, `rmap_walk_locked()`, `rmap_walk_anon()`, `rmap_walk_file()`), referenced/cleaning helpers (`folio_referenced()`, `folio_mkclean()`, `mapping_wrprotect_range()`), and unmap/migration engines (`try_to_unmap()`, `try_to_migrate()`).
- Dependencies: anon_vma interval trees, address_space interval tree, folio/mapcount accounting, MMU notifier ranges, TLB flushing, THP/hugetlb, migration entries, device-exclusive entries, memcg/LRU stats.
- Integration role: this is one of the central MM coordination layers. It ties physical folios back to VMAs and page tables so reclaim, migration, mlock, dirtying, fork/COW, and device memory handoff can operate correctly.
- Risks/study notes: concurrency rules are dense and critical. The long lock-order comment at the top is part of the design, not documentation fluff. Many helpers depend on subtle interactions between folio lock, anon_vma root lock, page-table lock, RCU, and MMU notifier ranges. Batched TLB flush support under `CONFIG_ARCH_WANT_BATCHED_UNMAP_TLB_FLUSH` materially changes unmap behavior and is easy to overlook.

## `sources/bpf-next/mm/rodata_test.c`
- Purpose: runtime functional self-test for read-only data protection after `mark_rodata_ro`.
- Important symbols/config: static `rodata_test_data`, `rodata_test()`, `copy_to_kernel_nofault()` probe, and alignment checks against `__start_rodata` / `__end_rodata`.
- Dependencies: rodata test interface header, nofault kernel copy helper, architecture section symbols.
- Integration role: very small diagnostic hook validating that `.rodata` is both write-protected and page-aligned.
- Risks/study notes: the test is intentionally destructive-if-broken; a successful `copy_to_kernel_nofault()` indicates a major protection failure. It only verifies one constant and section alignment, so it is a smoke test, not exhaustive coverage.

## `sources/bpf-next/mm/secretmem.c`
- Purpose: implementation of secret memory via `memfd_secret(2)` and a dedicated pseudo-filesystem/file type whose pages are removed from the direct map.
- Important symbols/config: feature toggle `secretmem_enable`, usage count `secretmem_users`, fault handler `secretmem_fault()`, VMA setup `secretmem_mmap_prepare()`, file/inode ops (`secretmem_fops`, `secretmem_iops`), address_space ops `secretmem_aops`, syscall `memfd_secret`, and filesystem init `secretmem_init()`.
- Dependencies: pseudo-fs/mount infrastructure, memfd/anon inode helpers, page cache folios, direct-map manipulation (`set_direct_map_invalid_noflush`, `set_direct_map_default_noflush`), TLB flushing, mlock policy (`VMA_LOCKED`), unevictable mappings.
- Integration role: creates sealed-like anonymous files backed by folios that are inaccessible through the kernel direct map, faulted in on demand, mlocked, excluded from dumps, and prevented from migration.
- Risks/study notes: fault path allocates a zeroed folio, invalidates its direct map, inserts it into page cache, then flushes kernel TLBs. `secretmem_setattr()` forbids resizing once size is nonzero. `secretmem_migrate_folio()` always returns `-EBUSY`, so these pages are intentionally sticky. The security property here depends on `can_set_direct_map()` support and on restoring the direct map during folio free.
