# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_seq64.h

Source group: `group-001329-13893e3019c1`
Grouped report: `Docs/researches/groups/group-001329-13893e3019c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_seq64.h`
Purpose: declares the seq64 pool structure and public lifecycle/allocation/mapping helpers. Important symbols are `AMDGPU_MAX_SEQ64_SLOTS`, `struct amdgpu_seq64`, and the `init/fini/alloc/free/map/unmap` prototypes. Integration role: this header exposes the per-device seq64 allocator state (`sbo`, GPU/CPU addresses, bitmap) to the rest of AMDGPU. Study note: the `free` prototype names its parameter `gpu_addr`, while the implementation computes the slot index from the reserved VA base; callers should be checked carefully.
