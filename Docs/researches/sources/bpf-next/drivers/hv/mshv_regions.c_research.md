# Research: sources/bpf-next/drivers/hv/mshv_regions.c

Source group: `group-001876-a250391d6f6f`
Grouped report: `Docs/researches/groups/group-001876-a250391d6f6f_research.md`

## `sources/bpf-next/drivers/hv/mshv_regions.c`
Purpose: guest-memory region management for `mshv_root`, including pinned and movable RAM, HMM faulting, Hyper-V GPA map/unmap/share operations, and MMU notifier invalidation.

Important symbols/configuration: region creation sets `hv_map_flags` from `MSHV_SET_MEM_BIT_WRITABLE` / `EXECUTABLE`; chunked processing uses `mshv_chunk_stride()` to opportunistically batch 2M huge-page mappings when backing pages are compound-head PMD folios and the guest range is aligned. `mshv_region_map()`, `unmap()`, `share()`, and `unshare()` all dispatch through `mshv_region_process_range()`. Movable-memory support uses `mmu_interval_notifier`, `hmm_range_fault()`, and on-demand remap after GPA intercepts; pinned memory uses `pin_user_pages_fast(..., FOLL_LONGTERM)`.

Dependencies/integration: relies on `mshv_root.h` region/partition types and Hyper-V GPA/SPA access hypercalls. It is consumed by partition memory mapping and by GPA intercept handling in `mshv_root_main.c`.

Risks: invalidation failures are explicitly “serious” because stale hypervisor mappings to freed pages can crash the host. `mshv_region_destroy()` refuses to proceed if reclaiming shared host access for encrypted partitions fails, intentionally leaking rather than unpinning inaccessible memory. Huge-page batching only supports 2M and returns `-EINVAL` for unsupported compound orders, which can abort range processing rather than gracefully falling back. HMM fault/remap ordering is delicate and depends on sequence retry plus `mreg_mutex`.

Study notes: the key design split is pinned upfront mapping versus movable no-access mapping plus fault-driven population; read this alongside `mshv_handle_gpa_intercept()`.
