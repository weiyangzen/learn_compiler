# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_hdp.h

Source group: `group-001325-2d6f4f753708`
Grouped report: `Docs/researches/groups/group-001325-2d6f4f753708_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_hdp.h`
- Purpose: HDP interface/type definitions.
- Important symbols/configuration: `struct amdgpu_hdp_ras`, `struct amdgpu_hdp_funcs`, `struct amdgpu_hdp`, and prototypes for RAS init plus flush/invalidate helpers.
- Dependencies: includes RAS common types.
- Integration role: defines the HDP vtable and per-device state used by `amdgpu_hdp.c` and ASIC-specific HDP blocks.
- Risks: no defensive wrappers around function pointers here; correctness depends on callers choosing between `asic_funcs` and `hdp.funcs` consistently.
- Study notes: read alongside `amdgpu_hdp.c`; there is little standalone logic in the header.
