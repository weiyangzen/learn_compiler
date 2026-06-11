# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vm.h

Source group: `group-001332-dcbb5932e9dd`
Grouped report: `Docs/researches/groups/group-001332-dcbb5932e9dd_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vm.h`
- Purpose: public/internal contract for AMDGPU GPUVM state, page-table flags, update backends, and manager/VM structures.
- Important symbols/config: PTE/PDE bit definitions across ASIC generations (`AMDGPU_PTE_*`, `AMDGPU_PDE_*`, `AMDGPU_VM_NORETRY_FLAGS*`), VMHUB numbering macros, reserved VA regions, `AMDGPU_VM_USE_CPU_FOR_*`, `enum amdgpu_vm_level`, `struct amdgpu_vm`, `struct amdgpu_vm_manager`, `struct amdgpu_vm_update_params`, `struct amdgpu_vm_update_funcs`.
- Dependencies: includes DRM scheduler/file, TTM BO, Linux xarray/kfifo/rbtree, AMDGPU sync/ring/TTM headers.
- Integration role: centralizes shared state used by `amdgpu_vm.c`, CPU/SDMA update backends, page-table walker code, and fault/TLB helpers. Inline helpers like `amdgpu_vm_tlb_seq()` and eviction lock wrappers encode concurrency rules.
- Risks: header bakes in hardware-version-specific flag layouts via macros such as `AMDGPU_PTE_PRT_FLAG(adev)` and `AMDGPU_PDE_PTE_FLAG(adev)`; misuse can silently program wrong bits on newer IP. `struct amdgpu_vm` is large and stateful, so consumers must respect ownership rules documented in comments.
- Study notes: this file is the map for the subsystem. Understand flag macros, the BO state lists inside `struct amdgpu_vm`, and the backend abstraction before reading implementation files.
