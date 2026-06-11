# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vm_tlb_fence.c

Source group: `group-001332-dcbb5932e9dd`
Grouped report: `Docs/researches/groups/group-001332-dcbb5932e9dd_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vm_tlb_fence.c`
- Purpose: asynchronous fence wrapper that turns “page-table update completed” into “PASID-specific GPU TLB flush completed.”
- Important symbols/config: `struct amdgpu_tlb_fence` stores base fence, dependency, work item, device, and PASID; `amdgpu_tlb_fence_work()` waits dependency, calls `amdgpu_gmc_flush_gpu_tlb_pasid(..., 2, true, 0)`, sets fence error on failure, then signals; `amdgpu_vm_tlb_fence_create()` allocates the fence or falls back to synchronous waiting/flushing on OOM.
- Dependencies: Linux `dma_fence`, generic workqueue, GMC TLB flush hook, `vm->tlb_fence_context` and `tlb_seq`.
- Integration role: used by `amdgpu_vm_tlb_flush()` when `need_tlb_fence` is set, so PT BO lifetimes can be tied to an explicit post-update TLB invalidation fence.
- Risks: work runs on the generic workqueue with a visible `TODO` about needing a dedicated queue; flush is hardcoded to `pasid` and `xcc 0` in this file, so wider partition/multi-instance behavior is outside this implementation.
- Study notes: small file, but important for understanding why some VM updates add a bookkeeping fence to the root reservation object instead of relying only on update completion.
