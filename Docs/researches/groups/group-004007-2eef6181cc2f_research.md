## `sources/bpf-next/mm/memory-failure.c`

Purpose: core Linux MM handler for hardware-poisoned pages and soft-offline operations. It turns low-level PFN corruption reports into page isolation, unmapping, file-cache truncation, process signaling, accounting, and deferred workqueue processing.

- Important symbols/config:
  - Sysctls: `memory_failure_early_kill`, `memory_failure_recovery`, `enable_soft_offline` via `memory_failure_table`.
  - Global state: `num_poisoned_pages`, `hw_memory_failure`, `mf_mutex`, per-node `memory_failure_stats`, `pfn_space_itree` for PFNs not backed by `struct page`.
  - Entry points: `memory_failure()`, `memory_failure_queue()`, `unpoison_memory()`, `soft_offline_page()`.
  - Poison helpers: `page_handle_poison()`, `SetPageHWPoisonTakenOff()`, `get_hwpoison_page()`, `unmap_poisoned_folio()`.
  - Kill path: `collect_procs_*()`, `kill_proc()`, `kill_procs()`, `kill_accessing_process()`.
  - Page-state dispatch: `error_states[]` with handlers such as `me_pagecache_clean()`, `me_swapcache_dirty()`, `me_huge_page()`, `me_kernel()`.
  - Optional feature blocks materially change behavior: `CONFIG_KSM`, `CONFIG_FS_DAX`, `CONFIG_HUGETLB_PAGE`, `CONFIG_TRANSPARENT_HUGEPAGE`.

- Dependencies/integration:
  - Deeply coupled to MM internals: folios, rmap, swap, hugetlb, DAX, page migration, memcg, hotplug, sysctl, tracepoints (`trace/events/memory-failure.h`).
  - Exports hooks for other subsystems/drivers: `hwpoison_filter_register()`, `mf_dax_kill_procs()`, `register_pfn_address_space()`, `memory_failure_queue()`, `unpoison_memory()`.
  - Device/DAX handling routes through `dev_pagemap` callbacks first, then generic SIGBUS/unmap fallback.
  - Uses per-CPU FIFO + workqueue so IRQ-context reporters can defer heavy recovery into process context.

- Integration role:
  - This is the policy/coordination layer above architecture error detection. It bridges hardware or platform PFN reports to VM containment.
  - It also acts as ABI-adjacent infrastructure via sysctls, sysfs stats, exported symbols, and signal semantics (`SIGBUS` with `BUS_MCEERR_*`).

- Risks:
  - Concurrency is the dominant hazard: comments repeatedly note races with allocation/free, THP split, unmap, page cache teardown, and hugetlb demotion.
  - Recovery often degrades to `MF_FAILED`/`MF_IGNORED`; poisoned pages can remain accessible until later fault or kill path.
  - Several branches intentionally accept leaks or partial isolation, especially swapcache, shmem, and hugetlb raw-subpage tracking.
  - Lock ordering is delicate (`mf_mutex`, page/folio locks, RCU, `i_mmap`, hotplug/PCP interactions); the code explicitly works around deadlocks.
  - Behavior differs sharply by page type and config, so testing needs page-state-specific coverage.

- Study notes:
  - Read `memory_failure()` as the main control flow: PFN classification -> hugetlb special case -> mark poison -> pin/ref validation -> THP split -> unmap/kill -> state-specific action.
  - The four result classes (`MF_IGNORED`, `MF_FAILED`, `MF_DELAYED`, `MF_RECOVERED`) are the key reporting model.
  - `collect_procs_*()` plus `hwpoison_walk_ops` show two address-discovery strategies: rmap-based collection and page-table walk for current-task AR delivery.
  - Hugetlb has its own sub-framework (`raw_hwp_page`, `hugetlb_update_hwpoison()`) because poison may apply to subpages of a huge folio.
  - Soft offline is intentionally separate from hard poison: it prefers migration/invalidation and avoids killing tasks.

## `sources/bpf-next/mm/memory-tiers.c`

Purpose: implements memory-tier objects, node-to-tier assignment, abstract-distance based grouping, demotion target construction, and related sysfs/notifier plumbing for NUMA tiered memory.

- Important symbols/config:
  - Core structs: `memory_tier`, `demotion_nodes`, `node_memory_type_map`.
  - Global registries: `memory_tiers`, `default_memory_types`, `node_memory_types[]`, `default_dram_type`, `node_demotion`.
  - Initialization: `memory_tier_init()` (`subsys_initcall`), `memory_tier_late_init()` (`late_initcall`).
  - Tier management: `find_create_memory_tier()`, `set_node_memory_tier()`, `clear_node_memory_tier()`, `destroy_memory_tier()`.
  - Memory-type API: `alloc_memory_type()`, `put_memory_type()`, `mt_find_alloc_memory_type()`, `init_node_memory_type()`, `clear_node_memory_type()`.
  - Abstract distance API: `register_mt_adistance_algorithm()`, `mt_calc_adistance()`, `mt_set_default_dram_perf()`, `mt_perf_to_adistance()`.
  - NUMA migration helpers under `CONFIG_NUMA_MIGRATION`: `node_is_toptier()`, `node_get_allowed_targets()`, `next_demotion_node()`, `establish_demotion_targets()`.
  - Sysfs: per-tier device attribute `nodelist`; global `/sys/kernel/mm/numa/demotion_enabled` when enabled by config.

- Dependencies/integration:
  - Tied to NUMA node metadata (`pg_data_t->memtier`), memory hotplug notifications, sysfs/device model, and blocking notifier chains.
  - External algorithms/plugins can supply abstract distance through notifier callbacks instead of hardcoded topology rules.
  - Demotion integrates with reclaim/migration policy via exported target-selection helpers and `numa_demotion_enabled`.
  - Uses `node_states`, `find_next_best_node()`, `node_distance()`, and online-memory guards to react to topology changes.

- Integration role:
  - Provides the kernel’s shared tiering model: memory nodes are grouped into distance buckets, exposed as devices, and used to drive demotion/promotion policy.
  - Serves as the coordination point between firmware/device-reported performance, hotplug, and reclaim-time placement decisions.

- Risks:
  - Tier correctness depends on external abstract-distance providers; if none register, code falls back to default DRAM assumptions.
  - DRAM performance-based abstraction can be disabled globally on mismatch (`default_dram_perf_error`), changing policy behavior for later nodes.
  - Demotion tables are updated concurrently with readers; code relies on RCU and “before+disable / disable+after” visibility guarantees rather than full transactional consistency.
  - `next_demotion_node()` uses random selection among equally preferred targets, so behavior is intentionally nondeterministic.
  - Lifetime handling is subtle: `pgdat->memtier` is RCU-managed, while `memory_dev_type` nodes and tier device objects are reference-counted separately.

- Study notes:
  - Start from `memory_tier_init()` and `memory_tier_late_init()` to understand boot-time layering: subsystem registration -> default memtype creation -> assign tiers to nodes -> build demotion graph.
  - `find_create_memory_tier()` groups `memory_dev_type` objects into coarse `MEMTIER_CHUNK_SIZE` distance buckets and registers each bucket as a virtual device.
  - `establish_demotion_targets()` is the main policy routine: clear prior targets, choose preferred nodes from the next-lower tier by best NUMA distance, then derive fallback masks.
  - `folio_use_access_time()` shows the file’s runtime effect on folio metadata reuse when memory tiering mode is active.
  - The hotplug notifier only handles first-memory-added and last-memory-removed cases visible here; node reassignment semantics in other cases are outside this snippet.
