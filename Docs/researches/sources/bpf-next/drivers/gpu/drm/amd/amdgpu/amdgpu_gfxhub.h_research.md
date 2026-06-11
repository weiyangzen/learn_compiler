# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gfxhub.h

Source group: `group-001325-2d6f4f753708`
Grouped report: `Docs/researches/groups/group-001325-2d6f4f753708_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gfxhub.h`
- Purpose: tiny interface header for GFXHUB-specific VM/GART operations.
- Important symbols/configuration: `struct amdgpu_gfxhub_funcs` exposes callbacks for FB location, MC offset, VM PT setup, GART enable/disable, fault defaults, init, XGMI info, UTCL2 harvest, mode2 save/restore, and halt.
- Dependencies: all callbacks operate on `struct amdgpu_device`; implementations live in generation-specific GFXHUB code not shown here.
- Integration role: lets common GMC/VM code talk to the graphics VM hub through a narrow per-ASIC vtable.
- Risks: there are no defaults or wrappers here, so missing callback setup elsewhere will fail at runtime rather than compile time.
- Study notes: this file is purely an interface surface; it matters mainly when mapping call sites back to per-ASIC gfxhub implementations.
