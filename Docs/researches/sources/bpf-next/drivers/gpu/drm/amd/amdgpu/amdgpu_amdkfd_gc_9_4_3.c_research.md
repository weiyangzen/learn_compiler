# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gc_9_4_3.c

Source group: `group-001319-f489da0b73c4`
Grouped report: `Docs/researches/groups/group-001319-f489da0b73c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gc_9_4_3.c`
- Purpose: GFX9.4.3-specific backend for multi-XCC hardware, with custom PASID/VMID mapping, HQD load, SDMA ops, and richer trap-mask translation.
- Important symbols/configuration: `kgd_gfx_v9_4_3_hqd_sdma_*`, `kgd_gfx_v9_4_3_set_pasid_vmid_mapping`, `kgd_gfx_v9_4_3_hqd_load`, trap mask `sw<->hw` mappers, `kgd_gfx_v9_4_3_set_address_watch`, `kgd_gfx_v9_4_3_hqd_sdma_get_doorbell`, and `gc_9_4_3_kfd2kgd`.
- Dependencies/integration: uses `GET_INST`, `WREG32_XCC`, ATHUB, OSSSYS LUT programming, and reuses Aldebaran trap enable/launch-mode plus many GFX9 shared helpers.
- Risks/study notes: AID/XCC LUT programming is subtle and stateful because `IH_VMID_LUT_INDEX` is saved/restored; compute HQD load still relies on guessed 64-bit WPTR reconstruction; `clear_address_watch` is a no-op stub returning `0`.
