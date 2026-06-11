# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vm.c

Source group: `group-001332-dcbb5932e9dd`
Grouped report: `Docs/researches/groups/group-001332-dcbb5932e9dd_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vm.c`
- Purpose: core GPU virtual memory manager for BO-to-VA mapping, page-table lifecycle, validation, fault handling, VMID/TLB coordination, per-VM accounting, and PASID lookup.
- Important symbols/config: interval tree over `amdgpu_bo_va_mapping`; VM BO state machine helpers (`_evicted`, `_moved`, `_idle`, `_invalidated`, `_relocated`, `_done`); `amdgpu_vm_validate()`, `amdgpu_vm_update_range()`, `amdgpu_vm_bo_update()`, `amdgpu_vm_handle_moved()`, `amdgpu_vm_clear_freed()`, `amdgpu_vm_flush()`, `amdgpu_vm_handle_fault()`, `amdgpu_vm_init()/fini()`, `amdgpu_vm_manager_init()/fini()`.
- Dependencies: deep coupling to TTM/DRM reservation objects and fences, scheduler entities, page-table backends via `vm->update_funcs`, KFD/SVM, XGMI, GMC flush/mapping hooks, ring submission, and xarray PASID tracking.
- Integration role: owns the high-level VM state machine while delegating actual PTE/PDE writes to CPU or SDMA backends and hierarchy walking/allocation to `amdgpu_vm_pt.c`; also exposes ioctl-level VMID reservation and fault-recovery entry points.
- Risks: many paths depend on correct reserve/lock ordering (`status_lock`, `eviction_lock`, root BO resv, per-BO resv); failure paths in validation/update can leave BOs on transitional lists until next recovery; unlocked invalidation/TLB fencing logic is subtle and easy to regress.
- Study notes: read in layers: 1) BO state lists, 2) map/unmap/update APIs, 3) submission-time validate/flush flow, 4) init/fini and PASID fault path. The comments around `generation`, `tlb_seq`, and “always valid” BOs explain most control flow.
