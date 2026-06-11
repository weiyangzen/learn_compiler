# Research: sources/bpf-next/mm/memory-failure.c

Source group: `group-004007-2eef6181cc2f`
Grouped report: `Docs/researches/groups/group-004007-2eef6181cc2f_research.md`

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
