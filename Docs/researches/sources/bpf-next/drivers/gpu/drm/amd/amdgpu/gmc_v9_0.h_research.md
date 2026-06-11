# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v9_0.h

Source group: `group-001347-bb199053667e`
Grouped report: `Docs/researches/groups/group-001347-bb199053667e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gmc_v9_0.h`
- Purpose: public header exposing `gmc_v9_0_ip_funcs`, `gmc_v9_0_ip_block`, and `gmc_v9_0_restore_registers`.
- Important symbols/dependencies: unlike earlier headers, it exports both the full function table and a restore helper.
- Integration/risk/study notes: `gmc_v9_0_restore_registers` matters for resume flows involving saved DCE state; the header itself contains no policy.
