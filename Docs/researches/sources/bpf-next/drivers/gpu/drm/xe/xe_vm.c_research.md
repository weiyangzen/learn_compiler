# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_vm.c

Source group: `group-001845-2ee48e6680d9`
Grouped report: `Docs/researches/groups/group-001845-2ee48e6680d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_vm.c`
Purpose: central Xe GPU virtual memory implementation. It owns VM lifetime, VMA creation/destruction, bind/unbind/prefetch ioctls, rebind after eviction/userptr invalidation, fault-mode helpers, compute-mode preempt fencing, PAT/PTE encoding, snapshots, and fault reporting.

Important symbols/configuration: `xe_vm_create()`, `xe_vm_close_and_put()`, `xe_vm_bind_ioctl()`, `xe_vm_rebind()`, `preempt_rebind_work_func()`, `ops_execute()`, `xe_vm_invalidate_vma()`, `xe_vm_snapshot_*()`. Mode flags (`XE_VM_FLAG_*`) drive very different paths: long-running/preempt-fence mode, fault mode, scratch-page mode, migration VM, no-overcommit. PAT/PTE helpers (`xelp_*encode*`) define hardware page-table encoding.

Dependencies: heavily layered on DRM GPUVM/GPUSVM (`drm_gpuvm_*`, `drm_exec`, `drm_gpuva_*`), dma-resv/fences, Xe BO/PT/migrate/SVM/sync/TLB invalidation/exec queue subsystems, and platform workarounds (`XE_GT_WA`). It also depends on generated OOB workaround tables and UAPI structs from `xe_drm.h`.

Integration role: this is the VM control-plane glue between userspace ioctls and low-level page-table update jobs. It converts high-level GPUVA ops into `xe_vma_ops`, prepares/locks BOs and VM reservations, submits PT updates per tile, records fences, and coordinates with page-fault and preempt/rebind flows so VM changes stay ordered against execution.

Risks: lock ordering is intricate (`vm->lock`, vm dma-resv, external BO dma-resv, SVM notifier lock, exec queue locks); many helpers assume exact lock state. Error-unwind paths are complex around remap/unmap and async destruction. Fault mode and LR/preempt-fence mode intentionally diverge, so bugs often come from assuming one mode’s semantics in the other. Purged/purgeable BO handling and userptr invalidation retries can easily create stale mapping or unexpected `-EAGAIN/-ENODATA` behavior.

Study notes: start with `xe_vm_create()`, then the bind pipeline `vm_bind_ioctl_ops_create()` -> `vm_bind_ioctl_ops_parse()` -> `vm_bind_ioctl_ops_execute()` -> `ops_execute()`. For compute/LR VMs, study `xe_vm_add_compute_exec_queue()`, `wait_for_existing_preempt_fences()`, and `preempt_rebind_work_func()`. For fault-mode/SVM behavior, focus on `xe_vma_rebind()`, `xe_vm_range_rebind()/unbind()`, and the invalidation helpers.
