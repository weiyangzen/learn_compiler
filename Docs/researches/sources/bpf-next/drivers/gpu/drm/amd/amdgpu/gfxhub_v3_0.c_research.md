# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0.c

Source group: `group-001346-5d70fa049aae`
Grouped report: `Docs/researches/groups/group-001346-5d70fa049aae_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0.c`
- Purpose: GFXHUB 3.0 backend for GC 11.0.0-class devices, continuing the v2.x pattern with updated register names and a CP fault-halt override.
- Important symbols/config: `gfxhub_v3_0_funcs`, `gfxhub_v3_0_vmhub_funcs`, `regCP_DEBUG` update in `gfxhub_v3_0_set_fault_enable_default`, `amdgpu_noretry` for VMID retry policy.
- Dependencies: GC 11.0.0 headers, SR-IOV checks, `amdgpu_vmhub`, common SOC15 helpers.
- Integration role: selected by `gmc_v11_0_set_gfxhub_funcs` for default GC 11.0.x parts.
- Risks: uses global `amdgpu_noretry` rather than `adev->gmc.noretry`, so policy is broader and easier to misread. VF paths skip some programming and rely on PF.
- Study notes: the main semantic addition vs v2.1 is explicit CP behavior on page faults.
