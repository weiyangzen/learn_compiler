# Research: sources/bpf-next/drivers/gpu/drm/msm/msm_gem_vma.c

Source group: `group-001721-b580c0d6f210`
Grouped report: `Docs/researches/groups/group-001721-b580c0d6f210_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/msm_gem_vma.c`
- Purpose: manages GPU virtual address mappings and the VM_BIND ioctl path, including VMA lifecycle, page-table operation logging, async VM update jobs, and VM teardown.
- Important symbols: `struct msm_vm_op` models deferred MAP/UNMAP pgtable work; `struct msm_vm_bind_job` wraps a scheduler job plus copied userspace ops and preallocated MMU pages; `msm_gem_vm_create()` builds either kernel-managed or userspace-managed (`VM_BIND`) GPUVMs.
- VMA lifecycle: `msm_gem_vma_new()` allocates/links a `drm_gpuva`; managed VMs allocate addresses through `drm_mm`; `msm_gem_vma_map()` / `_unmap()` call MMU map/unmap helpers and track `mapped`; `msm_gem_vma_close()` removes bookkeeping and range allocation.
- GPUVM state machine integration: `msm_gpuvm_ops` hooks `sm_step_map`, `sm_step_remap`, and `sm_step_unmap` translate DRM GPUVA state-machine callbacks into queued `msm_vm_op`s. The unmap path special-cases in-place remap so flag changes can avoid touching page tables.
- VM_BIND flow in `msm_ioctl_vm_bind()`: parse ops, count prealloc pages, lock VM/objects with `drm_exec`, pin BOs, prepare state-machine changes, arm the scheduler job, export/output fences, attach kernel fences to BOs, and enqueue on the VM_BIND scheduler entity.
- Robustness features: `vm_log()` records VM operations in a ring buffer; `msm_gem_vm_unusable()` marks the VM dead and dumps the log when page-table updates partially fail; unmanaged VMs have a prealloc throttle.
- Dependencies/integration: uses DRM GPUVM, DRM scheduler, MSM MMU ops, syncobj helpers, LRU pinning, and fault/hang recovery via `vm->unusable`.
- Risks/study notes: partial VM update failures intentionally poison the VM; managed and unmanaged VMs have materially different locking rules; correctness depends on careful object ref ownership across async unmaps/remaps.
