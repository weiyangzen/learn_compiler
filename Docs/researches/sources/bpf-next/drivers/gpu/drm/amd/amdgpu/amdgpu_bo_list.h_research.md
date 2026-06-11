# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_bo_list.h

Source group: `group-001320-82d3b3aba3a6`
Grouped report: `Docs/researches/groups/group-001320-82d3b3aba3a6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_bo_list.h`
- Purpose: shared definitions for BO list objects used by the ioctl layer and command submission.
- Important symbols: `struct amdgpu_bo_list_entry` carries `bo`, resolved `bo_va`, priority, optional HMM range, and `user_invalidated` state. `struct amdgpu_bo_list` is a flexible-array, RCU-freed, refcounted container with special slots for GDS/GWS/OA BOs and `first_userptr` partitioning.
- Dependencies/integration: exports iteration macros `amdgpu_bo_list_for_each_entry` and `amdgpu_bo_list_for_each_userptr_entry`, plus constructors/refcount APIs.
- Risks/study notes: the flexible array is annotated `__counted_by(num_entries)`, so consumers must preserve `num_entries` correctness. The header shows that BO lists later carry per-entry VM/userptr validation state, even though creation in `amdgpu_bo_list.c` only initializes a subset.
