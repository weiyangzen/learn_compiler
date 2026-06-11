# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gds.h

Source group: `group-001324-5df64c7cee37`
Grouped report: `Docs/researches/groups/group-001324-5df64c7cee37_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gds.h`
- Purpose: simple shared definitions for GDS/GWS/OA resource sizing and register offsets.
- Important symbols/config: `struct amdgpu_gds` holds resource sizes and `gds_compute_max_wave_id`; `struct amdgpu_gds_reg_offset` defines register offsets for memory base/size, GWS, and OA.
- Integration role: type-only header for other GDS-related units.
- Risks/study notes: no logic here; semantics come from users of these size/offset fields.
