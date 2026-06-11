# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/ih_v6_0.h

Source group: `group-001348-820ca7352b9f`
Grouped report: `Docs/researches/groups/group-001348-820ca7352b9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/ih_v6_0.h`
- Purpose: minimal declaration header exposing `ih_v6_0_ip_block`.
- Important symbols/config: `extern const struct amdgpu_ip_block_version ih_v6_0_ip_block;`.
- Dependencies/integration: included by code selecting or registering IH v6.0 support.
- Risks/study notes: no logic here; the file mainly marks the public entry point for the C implementation.
