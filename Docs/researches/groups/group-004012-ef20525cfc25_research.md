## `sources/bpf-next/mm/nommu.c`
Purpose: NOMMU replacement for core `mm` behaviors. It implements `mmap`/`munmap`/`mremap`/`brk`/remote access for systems without virtual memory, and degrades or stubs VM features that rely on page-table-backed remapping.

Important symbols/configuration:
- Global NOMMU region state: `nommu_region_tree`, `nommu_region_sem`, `vm_region_jar`, `mmap_pages_allocated`.
- Allocation wrappers collapse `vmalloc*`/`vzalloc*` into `kmalloc`/`krealloc`-style behavior: `__vmalloc_noprof()`, `vmalloc_user_noprof()`, `vmalloc_to_page()`.
- Unsupported MMU-style APIs hard-fail or stub: `vmap()`, `vunmap()`, `vm_map_ram()`, `vm_unmap_ram()`, `free_vm_area()`, `filemap_fault()`, `filemap_map_pages()`.
- Mapping validation path: `validate_mmap_request()` -> `determine_vm_flags()` -> `do_mmap_shared_file()` / `do_mmap_private()` -> `do_mmap()`.
- VMA/range management uses maple tree iterators (`VMA_ITERATOR`, `vma_iter_*`) plus an RB tree for shareable `vm_region`s.
- Config-sensitive pieces: `CONFIG_DEBUG_NOMMU_REGIONS`, `CONFIG_BPF_SYSCALL`, `CONFIG_MMAP_ALLOW_UNINITIALIZED`, `__ARCH_WANT_SYS_OLD_MMAP`.

Dependencies/integration role:
- Integrates with file ops (`mmap_capabilities`, `get_unmapped_area`, `mmap_file()`), LSM (`security_mmap_addr()`), address_space interval trees, icache maintenance, and mm syscalls.
- Shared mappings depend on filesystem/driver support; private mappings often fall back to copied memory via `alloc_pages_exact()` plus `kernel_read()`.
- Remote memory helpers (`access_remote_vm()`, `copy_remote_vm_str()`) are used by tracing/BPF/debug-style cross-process inspection on NOMMU.

Risks:
- Many VM APIs are deliberately unavailable; callers assuming MMU semantics will hit `BUG()` or `-EINVAL`.
- Sharing logic is subtle: overlap checks in `do_mmap()` distinguish exact/subset sharing versus driver-managed direct mappings.
- `do_mmap_private()` may allocate trimmed page ranges (`sysctl_nr_trim_pages`) and stores backing state in `vm_region`; lifetime and free path rely on `vm_usage`.
- `do_munmap()` only supports limited partial unmap behavior, especially forbidding splits for file-backed mappings.
- `__copy_remote_vm_str()` uses direct `strscpy()` from target address after VMA checks; behavior relies on NOMMU direct accessibility.

Study notes:
- Read `validate_mmap_request()`, `do_mmap()`, `split_vma()`, `do_munmap()`, and `nommu_shrink_inode_mappings()` together; they define the practical NOMMU mapping model.
- The file’s core abstraction is “VMA metadata over physically/directly accessible memory,” not true virtual remapping.

## `sources/bpf-next/mm/numa.c`
Purpose: minimal NUMA node-data allocation support plus fallback stubs for memory-hotplug node resolution.

Important symbols/configuration:
- Exported global `node_data[MAX_NUMNODES]`.
- `alloc_node_data()` allocates and zeroes `pg_data_t` from memblock, preferring node-local memory via `memblock_phys_alloc_try_nid()`.
- `alloc_offline_node_data()` allocates `pg_data_t` for offline nodes.
- Stub exports, compiled only if arch code does not provide them: `memory_add_physaddr_to_nid()` and `phys_to_target_node()`.

Dependencies/integration role:
- Early boot code depends on memblock, `early_pfn_to_nid()`, and `__va()` to establish per-node `pglist_data`.
- Hotplug / generic NUMA paths can fall back to the exported stub resolvers, defaulting to node 0.

Risks:
- Stubbed node-resolution helpers silently collapse unknown topology to node 0 after a one-time log, which is safe but topology-inaccurate.
- `alloc_offline_node_data()` assigns `node_data[nid]` but leaves the local `pgdat` variable unused; the function is intentionally minimal.

Study notes:
- This file is small but foundational: it is the bridge from parsed topology to concrete `NODE_DATA(nid)` structures.

## `sources/bpf-next/mm/numa_emulation.c`
Purpose: implements `numa=fake` boot-time NUMA emulation by rewriting physical NUMA memory descriptions into synthetic nodes and rebuilding related mappings/distances.

Important symbols/configuration:
- Command-line state: `emu_cmdline`, parser entry `numa_emu_cmdline()`.
- Physical-to-emulated tracking: `emu_nid_to_phys[MAX_NUMNODES]`.
- Core splitters:
  - `split_nodes_interleave()` for “split RAM into N fake nodes”.
  - `split_nodes_size_interleave()` / `_uniform()` for fixed-size or per-physical-node uniform splits.
- Block constructor: `emu_setup_memblk()`.
- Finalizer: `numa_emulation()` updates `numa_meminfo`, CPU-to-node mapping, PXM maps, and distance table.
- Config/arch coupling: includes `asm/numa.h`, `acpi/acpi_numa.h`; CPU mask maintenance differs under `CONFIG_DEBUG_PER_CPU_MAPS`.

Dependencies/integration role:
- Operates on `struct numa_meminfo` and mutates parsed topology before normal NUMA registration.
- Uses `absent_pages_in_range()` and `mem_hole_size()` to avoid counting holes as usable capacity.
- Calls `fix_pxm_node_maps()`, `numa_emu_update_cpu_to_node()`, `numa_set_distance()`, `numa_reset_distance()` to propagate the emulated topology.

Risks:
- Several failure paths disable emulation entirely and revert to identity mapping; emulation is best-effort.
- Split logic must respect `FAKE_NODE_MIN_SIZE`, DMA32 boundary handling, and holes; off-by-one/capacity errors would distort topology.
- Distance table parsing can consume optional `:` suffix distances from `emu_cmdline`; malformed or underspecified values fall back to physical distances/defaults.

Study notes:
- Focus on `numa_emulation()` plus the three split helpers; that is the full emulation pipeline.
- The design preserves physical distance semantics by mapping fake nodes back to source physical nodes through `emu_nid_to_phys`.

## `sources/bpf-next/mm/numa_memblks.c`
Purpose: owns the early NUMA memory-block model, distance table lifecycle, topology cleanup/normalization, and final registration of node ownership into memblock.

Important symbols/configuration:
- Distance-table state: `numa_distance_cnt`, `numa_distance`, `numa_reset_distance()`, `numa_set_distance()`, `__node_distance()`.
- Early topology state: `numa_nodes_parsed`, `numa_meminfo`, `numa_reserved_meminfo`.
- Memblk mutation helpers: `numa_add_memblk()`, `numa_add_reserved_memblk()`, `numa_remove_memblk_from()`, `numa_fill_memblks()`.
- Sanitization path: `numa_cleanup_meminfo()`.
- Registration path: `numa_memblks_init()` -> `numa_cleanup_meminfo()` -> `numa_emulation()` -> `numa_register_meminfo()`.
- Optional retained lookup helpers under `CONFIG_NUMA_KEEP_MEMINFO`: `phys_to_target_node()`, `memory_add_physaddr_to_nid()`.

Dependencies/integration role:
- Bridges firmware/arch NUMA parsers (`init_func`) to memblock node tagging via `memblock_set_node()`.
- Reconciles reserved/non-RAM ranges into `numa_reserved_meminfo`.
- Ensures hotplug policy correctness by clearing `MEMBLOCK_HOTPLUG` on nodes containing kernel-reserved memory in `numa_clear_kernel_node_hotplug()`.

Risks:
- `numa_cleanup_meminfo()` rejects overlapping ranges with different NIDs, but merges same-node overlaps and adjacent regions only when no foreign-node conflict exists; this logic is critical for valid topology.
- Distance-table allocation failure is sticky (`numa_distance = (void *)1LU`) until reset.
- `numa_fill_memblks()` mutates overlapping memblks in place to fill holes, which is convenient but nontrivial to reason about if later code assumes original extents.

Study notes:
- This file is the canonical source for early NUMA memblk invariants.
- Read `numa_cleanup_meminfo()` and `numa_register_meminfo()` together to understand what a “valid” NUMA meminfo means in this tree.

## `sources/bpf-next/mm/oom_kill.c`
Purpose: global and memcg OOM selection, victim marking/killing, optional panic policy, and MMU-only asynchronous OOM reaping.

Important symbols/configuration:
- Global control: `oom_lock`, `oom_adj_mutex`, `oom_killer_disabled`, `oom_victims`.
- Selection heuristics: `oom_badness()`, `constrained_alloc()`, `select_bad_process()`, `oom_evaluate_task()`.
- Victim lifecycle: `mark_oom_victim()`, `exit_oom_victim()`, `oom_kill_process()`, `__oom_kill_process()`.
- MMU-only reaper path under `CONFIG_MMU`: `oom_reaper` kthread, `queue_oom_reaper()`, `__oom_reap_task_mm()`, `oom_reap_task_mm()`.
- Sysctls under `CONFIG_SYSCTL`: `panic_on_oom`, `oom_kill_allocating_task`, `oom_dump_tasks`.
- User-facing syscall: `process_mrelease()` opportunistically reaps an exiting task’s memory.

Dependencies/integration role:
- Ties together task iteration, memcg scanning, cpuset/mempolicy constraints, notifier hooks, tracepoints, and MM teardown flags such as `MMF_OOM_SKIP` / `MMF_UNSTABLE`.
- Selection honors memcg OOM domains, NUMA/mempolicy eligibility, `oom_score_adj`, and special handling for allocating task preference.
- Reaper integrates with VMA walking and `zap_vma_for_reaping()` to free anonymous/private memory before full exit completes.

Risks:
- Concurrency is central: task/MM references, `task_lock`, `mmap_lock`, RCU iteration, and signal/MM lifetime must align.
- `oom_badness()` is intentionally heuristic; tasks with shared MM, `vfork`, or existing victim state can shift victim choice in ways that are not purely “largest RSS wins”.
- The reaper skips `VM_HUGETLB`/`VM_PFNMAP` and mostly ignores file-backed shared memory, so reclaimed memory may be partial.
- `oom_killer_disable()` is dangerous by design and only safe in narrow kernel-controlled contexts.

Study notes:
- The main control flow is `out_of_memory()` -> `constrained_alloc()` -> victim selection -> `oom_kill_process()`.
- For MMU systems, study how `MMF_OOM_REAP_QUEUED`, `MMF_OOM_SKIP`, and `TIF_MEMDIE` coordinate victim access to reserves and asynchronous reclaim.

## `sources/bpf-next/mm/page-writeback.c`
Purpose: dirty-page throttling and writeback control plane. It computes global/per-wb dirty limits, throttles dirtiers, tracks write bandwidth, and provides common folio writeback helpers.

Important symbols/configuration:
- Sysctl-backed knobs: `dirty_background_ratio`, `dirty_background_bytes`, `vm_dirty_ratio`, `vm_dirty_bytes`, `dirty_writeback_interval`, `dirty_expire_interval`, `vm_highmem_is_dirtyable`.
- Global domain state: `global_wb_domain`, `ratelimit_pages`, `writeback_set_ratelimit()`.
- Dirty throttling machinery:
  - availability/limit calculators: `global_dirtyable_memory()`, `domain_dirty_limits()`, `wb_calc_thresh()`, `cgwb_calc_thresh()`.
  - control model: `wb_position_ratio()`, `wb_update_dirty_ratelimit()`, `balance_dirty_pages()`.
  - per-call entrypoints: `balance_dirty_pages_ratelimited_flags()` and `balance_dirty_pages_ratelimited()`.
- Bandwidth tracking: `wb_domain_writeout_add()`, `wb_update_write_bandwidth()`, `__wb_update_bandwidth()`, `writeout_period()`.
- Folio helpers: `writeback_iter()`, `do_writepages()`, `filemap_dirty_folio()`, `folio_clear_dirty_for_io()`, `__folio_start_writeback()`, `__folio_end_writeback()`.

Dependencies/integration role:
- Integrates VM dirty accounting, backing-dev writeback (`bdi_writeback`/`wb_domain`), memcg writeback domains (`CONFIG_CGROUP_WRITEBACK`), CPU hotplug, tracepoints, and pagecache xarray tags.
- Filesystems use the folio helpers to mark data dirty, iterate writeback candidates, and account writeback completion.
- Throttling blends global state with per-wb and optional per-memcg constraints, so both storage speed and cgroup isolation affect dirtying pace.

Risks:
- The throttling math is nontrivial and intentionally feedback-based; small mistakes in `pos_ratio`, setpoints, or bandwidth estimation would create oscillation or stalls.
- Strict-limit BDIs (`BDI_CAP_STRICTLIMIT`) take a materially different path and rely on per-wb counters even when global dirty state is below freerun.
- Dirty accounting uses both folio flags and xarray tags with deliberate temporary incoherence during writeback preparation; callers must follow the helper contracts.
- `writeback_iter()` requires callers to exhaust the iterator instead of breaking early, especially for `WB_SYNC_ALL`.

Study notes:
- Read this in layers: dirtyable-memory calculation, per-domain thresholds, per-wb share calculation, throttling loop, then folio writeback helpers.
- The most important behavioral core is `balance_dirty_pages()` plus `wb_position_ratio()` and `wb_update_dirty_ratelimit()`.
