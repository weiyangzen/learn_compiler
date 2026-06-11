# Research: sources/bpf-next/drivers/gpu/drm/panthor/panthor_mmu.c

Source group: `group-001769-6a0319748bbb`
Grouped report: `Docs/researches/groups/group-001769-6a0319748bbb_research.md`

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_mmu.c`
- Purpose: implements Panthor GPU/MCU virtual memory management, MMU AS-slot lifecycle, VM object creation/destruction, VM_BIND execution, MMU fault handling, and related suspend/reset/debugfs hooks.
- Important symbols:
  - `struct panthor_mmu` tracks MMU IRQ, AS-slot allocation/LRU/fault masks, and global VM list/workqueue.
  - `struct panthor_vm` is the core per-address-space object: `drm_gpuvm`, page tables (`io_pgtable_ops`), async bind scheduler/entity, `drm_mm` auto-VA allocator, AS binding state, heap pool pointer, and fault/unusable flags.
  - `struct panthor_vm_op_ctx` preallocates all resources needed for sync/async map/unmap so VM_BIND jobs do not allocate in DMA-signaling paths.
  - `alloc_pt()` / `free_pt()` provide custom page-table allocation via `pt_cache`; root table uses page allocator, lower levels come from reserved per-op pages.
  - `panthor_vm_active()` / `panthor_vm_idle()` attach/detach VMs to hardware AS slots with LRU eviction when slots run out.
  - `panthor_vm_map_pages()` / `panthor_vm_unmap_pages()` drive `io_pgtable_ops`; `get_pgsize()` opportunistically uses 2M pages where aligned.
  - `panthor_gpuva_sm_step_map/remap/unmap()` are the `drm_gpuvm_ops` callbacks that keep the software VA tree and hardware page tables synchronized.
  - `panthor_vm_bind_job_*()` wraps async VM_BIND in `drm_sched`.
- Dependencies/configuration:
  - Heavy use of DRM GPUVM (`drm_gpuvm`, `drm_gpuva`, `drm_exec`, `drm_sched`), ARM LPAE `io-pgtable`, dma-resv, shmem GEM backing, and Panthor helpers from device/GEM/heap/GPU/scheduler code.
  - MMU register programming depends on constants/macros from `panthor_regs.h`.
  - `CONFIG_DEBUG_FS` adds GPUVA dump support.
- Integration role:
  - This is the glue between userspace VM ioctls/internal BO mappings and the hardware MMU.
  - Scheduler/group code calls `panthor_vm_active()`, `panthor_vm_idle()`, and reservation helpers so execution groups only run when a VM is backed by a valid AS slot.
  - Fault IRQs mark VMs bad and notify the scheduler through `panthor_sched_report_mmu_fault()`.
- Risks:
  - Correctness depends on strict lock ordering around `vm->op_lock` and `mmu->as.slots_lock`.
  - Async failures intentionally poison the VM (`unusable`) instead of attempting recovery; callers must recreate VMs.
  - Partial huge-page unmaps are tricky; remap logic widens locked/unmapped regions to satisfy ARM io-pgtable restrictions.
  - AS slot reuse and reset/suspend paths can easily regress if reference counts or LRU state drift.
- Study notes:
  - Follow `panthor_vm_exec_op()` as the central execution path.
  - The driver relies on preallocation and deferred cleanup to stay safe in fence-signaling contexts.
  - VM creation splits VA space into user/kernel portions and reserves a kernel auto-VA allocator for internal BOs.
