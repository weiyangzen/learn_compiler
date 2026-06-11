# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mca_v3_0.h

Source group: `group-001350-e66271609b73`
Grouped report: `Docs/researches/groups/group-001350-e66271609b73_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mca_v3_0.h`
- Purpose: extern declarations for MCA `3.0` RAS block objects.
- Important symbols: `mca_v3_0_mp0_ras`, `mca_v3_0_mp1_ras`, `mca_v3_0_mpio_ras`.
- Dependencies: relies on `struct amdgpu_mca_ras_block` being defined elsewhere.
- Integration role: allows other AMDGPU code to register or query these MCA block descriptors.
- Risks/study notes: no local logic.
