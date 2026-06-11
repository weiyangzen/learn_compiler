# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gfx.h

Source group: `group-001325-2d6f4f753708`
Grouped report: `Docs/researches/groups/group-001325-2d6f4f753708_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gfx.h`
- Purpose: type/constant/prototype header for the GFX IP block.
- Important symbols/configuration: queue limits (`AMDGPU_MAX_GFX_QUEUES`, `AMDGPU_MAX_COMPUTE_QUEUES`), partition enums (`SPX/DPX/TPX/QPX/CPX`), `struct amdgpu_gfx`, `struct amdgpu_mec`, `struct amdgpu_me`, `struct amdgpu_kiq`, `struct kiq_pm4_funcs`, `struct amdgpu_gfx_funcs`, and cleaner-shader/isolation state inside `struct amdgpu_gfx`.
- Dependencies: pulls in ring, RLC, IMU, RAS, SOC15, ring-mux, and XCP headers; the struct layout is a dependency hub for many other AMDGPU subsystems.
- Integration role: defines the shared ABI between generic GFX code and per-ASIC implementations. Function tables here are what backend IP blocks fill so `amdgpu_gfx.c` can stay mostly generation-agnostic.
- Risks: many fixed-size arrays are keyed by compile-time maxima (`AMDGPU_MAX_GC_INSTANCES`, `AMDGPU_MAX_GFX_RINGS`, `MAX_XCP`), so topology scaling depends on those ceilings. Macros like `NUM_XCC` and helper inlines assume callers provide consistent topology metadata.
- Study notes: `struct amdgpu_gfx` is the anchor. Read it top-to-bottom to see firmware state, ring arrays, queue ownership bitmaps, RAS hooks, partitioning, and cleaner-shader enforcement in one place.
