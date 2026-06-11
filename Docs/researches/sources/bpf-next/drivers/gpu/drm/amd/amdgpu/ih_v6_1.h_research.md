# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/ih_v6_1.h

Source group: `group-001348-820ca7352b9f`
Grouped report: `Docs/researches/groups/group-001348-820ca7352b9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/ih_v6_1.h`
- Purpose: declaration header for the IH 6.1 IP block entry point.
- Important symbols/config: `extern const struct amdgpu_ip_block_version ih_v6_1_ip_block;`.
- Dependencies/integration: used by version-selection code in amdgpu.
- Risks/study notes: header is intentionally trivial; all behavior is in the C file.
