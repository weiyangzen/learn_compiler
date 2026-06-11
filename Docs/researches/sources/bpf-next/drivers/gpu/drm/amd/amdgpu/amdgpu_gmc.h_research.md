# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gmc.h

Source group: `group-001325-2d6f4f753708`
Grouped report: `Docs/researches/groups/group-001325-2d6f4f753708_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gmc.h`
- Purpose: declarations and core data structures for the GPU memory controller and VM hubs.
- Important symbols/configuration: VA-hole macros (`AMDGPU_GMC_HOLE_*`), fault filter sizing constants, `enum amdgpu_memory_partition`, `struct amdgpu_vmhub`, `struct amdgpu_gmc_funcs`, `struct amdgpu_mem_partition_info`, `struct amdgpu_gmc_memrange`, and the large `struct amdgpu_gmc`.
- Dependencies: ties together IRQ, XGMI, RAS, VM, BO, and firmware-facing GMC operations.
- Integration role: this is the main shared state contract used by GMC implementations, VM management, TTM placement, fault handling, and sysfs partition management.
- Risks: several macros assume an `adev` symbol is in scope, which is convenient but brittle; `struct amdgpu_gmc` mixes topology, runtime state, register snapshots, and policy flags, so consumers must update fields consistently across reset and init paths.
- Study notes: focus on `amdgpu_gmc_funcs` first, then `struct amdgpu_gmc` fields that back the functions in `amdgpu_gmc.c` such as aperture addresses, fault-ring state, partition metadata, and KIQ flush policy flags.
