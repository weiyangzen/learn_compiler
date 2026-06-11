# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_object.h

Source group: `group-001327-334fdad0dfeb`
Grouped report: `Docs/researches/groups/group-001327-334fdad0dfeb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_object.h`
- Purpose: public BO declarations and small inline helpers for AMDGPU memory objects, VM mappings, and suballocator helpers.
- Important symbols: `struct amdgpu_bo_param` carries creation policy; `struct amdgpu_bo` embeds `ttm_buffer_object` plus placement, flags, VM metadata, parent pointer, notifier/KFD state; `struct amdgpu_bo_user` adds tiling/metadata; `struct amdgpu_bo_vm` adds flexible VM page-table entries.
- Configuration/constants: `AMDGPU_BO_INVALID_OFFSET`, `AMDGPU_BO_MAX_PLACEMENTS`, `AMDGPU_AMDKFD_CREATE_USERPTR_BO`. `amdgpu_mem_type_to_domain()` is the canonical mem_type/domain translation visible in many call sites.
- Dependencies: includes `amdgpu.h`, DRM UAPI domain bits, TTM types, optional `mmu_notifier`, and suballoc manager types.
- Integration role: defines the ABI between callers and `amdgpu_object.c`, including creation, mapping, sync, move notification, and preferred-domain helpers. Also exposes SA-suballocation helpers used by other subsystems.
- Risks: `AMDGPU_BO_MAX_PLACEMENTS` is only 3, so placement generation in the `.c` file depends on careful domain combinations. Several comments encode locking rules; violating them would race reservation or VM state.
- Study notes: the lock/ownership comments on `amdgpu_bo_va` and `amdgpu_bo` are important; this header documents what state is protected by BO reservation versus VM reservation.
