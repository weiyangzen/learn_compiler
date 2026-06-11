# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_svm.c

Source group: `group-001373-00f96d5ec406`
Grouped report: `Docs/researches/groups/group-001373-00f96d5ec406_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_svm.c`
Purpose: core KFD shared virtual memory implementation: range tracking, notifier integration, DMA mapping, GPU page-table updates, migration triggers, retry-fault recovery, queue eviction/restore, deferred range mutation, and CRIU checkpoint/restore metadata handling.

Important symbols/configuration:
- Global policy knobs: `AMDGPU_SVM_RANGE_RESTORE_DELAY_MS`, `AMDGPU_SVM_RANGE_RETRY_FAULT_PENDING`, and `max_svm_range_pages`.
- Range lifecycle helpers: `svm_range_new/free`, `svm_range_add`, `svm_range_split*`, `svm_range_clone`, `svm_range_unlink`, notifier add/remove/update.
- VRAM backing management: `struct svm_range_bo` refcounting, `svm_range_vram_node_new/free`, async release, eviction worker/fence handling.
- Mapping path: `svm_range_dma_map*`, `svm_range_map_to_gpu(s)`, `svm_range_unmap_from_gpu(s)`, `svm_range_get_pte_flags`, `svm_range_validate_and_map`.
- MMU-notifier/recovery path: `svm_range_cpu_invalidate_pagetables`, `svm_range_evict`, delayed `svm_range_restore_work`, deferred list worker.
- Retry fault path: `svm_range_restore_pages`, `svm_range_best_restore_location`, `svm_fault_allowed`, automatic unregistered-range creation.
- Userspace ioctl/CRIU path: `svm_range_set_attr`, `svm_range_get_attr`, `svm_ioctl`, `kfd_criu_*`.

Dependencies:
- Heavy coupling to Linux MM/HMM/MMU interval notifier APIs, DRM exec/TTM, dma-fence, DMA mapping, workqueues, interval trees, and page migration.
- AMDGPU-specific VM/PT update and fence APIs, XGMI topology/coherency checks, reset domains, IRQ timestamp handling, memory reservation accounting.
- KFD process/device bookkeeping, migration helpers, queue quiesce/resume, and SMI event emission.

Integration role:
- This is the central SVM coordinator between CPU VMAs, GPU page tables, device-local VRAM, process queue control, and userspace SVM ioctls.
- It emits SMI events for observability and depends on topology/XGMI information for placement and coherency decisions.

Risks:
- Concurrency is intricate: `svms->lock`, `prange->lock`, `prange->migrate_mutex`, mmap lock, notifier sequencing, spinlocks, and deferred work all interact.
- Several code paths intentionally allow partial success without rollback (`svm_range_set_attr` after transactional list updates), so failures can leave changed mappings/placement.
- Deferred child-range splitting plus notifier updates is fragile; `svm_range_skip_recover` and `child_list` handling deserve close review for stale faults/UAF prevention.
- Mapping correctness depends on architecture/version-specific `svm_range_get_pte_flags`; any new IP revision needs explicit treatment.
- VRAM eviction and BO reuse logic waits on list state/fences and uses spin loops (`list_empty_careful`), which are subtle under teardown or heavy contention.
- Some TODOs remain visible: deferred validation/map ops in `svm_range_handle_list_op`, and access-loss GPU unmaps in `svm_range_set_attr`.

Study notes:
- Read in layers: range model and locks first, then map/unmap/validate path, then notifier eviction/restore, then retry-fault recovery, then ioctl/CRIU code.
- The comments above `svm_range_validate_and_map`, `svm_range_add`, and notifier handlers are the key design notes.
- Watch how XNACK mode flips behavior: queue eviction/restore vs retry-fault-driven remap, memory reservation, and accessibility bitmap use.
