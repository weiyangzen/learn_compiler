# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v2_5.h

Source group: `group-001363-802e3704f391`
Grouped report: `Docs/researches/groups/group-001363-802e3704f391_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vcn_v2_5.h`
Header for VCN 2.5/2.6 block registration and VCN 2.6 poison-sub-block enumeration.

- Important symbols:
  `enum amdgpu_vcn_v2_6_sub_block` currently defines `AMDGPU_VCN_V2_6_VCPU_VCODEC`; exports `vcn_v2_5_ip_block` and `vcn_v2_6_ip_block`.
- Dependencies/configuration:
  the enum is used by the RAS poison query logic in the `.c` file.
- Integration role:
  supplies generation IDs for registration and a tiny ABI for VCN 2.6 RAS sub-block naming.
- Risks:
  the enum currently covers only one sub-block, so future poison sources would require extension.
- Study notes:
  unlike older headers, this one reflects feature growth beyond simple IP-block export by carrying RAS-related public identifiers.
