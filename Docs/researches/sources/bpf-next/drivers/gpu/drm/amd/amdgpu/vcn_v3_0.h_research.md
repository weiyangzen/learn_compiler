# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v3_0.h

Source group: `group-001364-70d5352197e9`
Grouped report: `Docs/researches/groups/group-001364-70d5352197e9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v3_0.h`
- Purpose: minimal public declaration header for the VCN 3.0 IP block.
- Important symbols/configuration: only exports `extern const struct amdgpu_ip_block_version vcn_v3_0_ip_block;`.
- Dependencies: relies on consumers already seeing the AMDGPU type definitions; this header itself introduces no helpers, enums, or configuration knobs.
- Integration role: lets the wider AMDGPU IP-discovery/registration code reference the VCN 3.0 implementation object without including the `.c` file.
- Risks: none visible beyond being intentionally thin; any future need for shared helpers would require expanding the interface.
- Study notes: treat it as the registration seam, not a behavior definition.
