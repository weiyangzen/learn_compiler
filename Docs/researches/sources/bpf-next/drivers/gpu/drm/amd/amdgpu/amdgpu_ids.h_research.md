# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ids.h

Source group: `group-001325-2d6f4f753708`
Grouped report: `Docs/researches/groups/group-001325-2d6f4f753708_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ids.h`
- Purpose: declarations and state structs for PASID and VMID management.
- Important symbols/configuration: `AMDGPU_NUM_VMID`, `struct amdgpu_vmid`, `struct amdgpu_vmid_mgr`, and public APIs for PASID and VMID lifecycle.
- Dependencies: mutexes, lists, dma-fence, and `amdgpu_sync`.
- Integration role: defines the shared state layout consumed by submission, VM management, and reset paths.
- Risks: the fixed 16-VMID maximum is encoded at the type level, so any future hardware expansion would need a broader redesign than just changing runtime counts.
- Study notes: `struct amdgpu_vmid` fields mirror the checks in `amdgpu_ids.c`: owner, last flush, flushed updates, GDS/GWS/OA allocation state, PASID, and mapping fence.
