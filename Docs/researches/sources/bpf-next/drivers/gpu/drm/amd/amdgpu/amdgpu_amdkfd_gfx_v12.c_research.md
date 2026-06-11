# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v12.c

Source group: `group-001319-f489da0b73c4`
Grouped report: `Docs/researches/groups/group-001319-f489da0b73c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v12.c`
- Purpose: partial GFX12 backend focused on interrupts, dump paths, wave control, debug traps, and address-watch setup.
- Important symbols/configuration: `init_interrupts_v12`, `hqd_dump_v12`, `hqd_sdma_dump_v12`, `wave_control_execute_v12`, `kgd_gfx_v12_*debug*`, trap mask conversion helpers, `kgd_gfx_v12_set_wave_launch_mode`, `kgd_gfx_v12_set_address_watch`, and `gfx_v12_kfd2kgd`.
- Dependencies/integration: uses `soc24_grbm_select`, GFX12 register maps, and KFD debug ioctl trap masks; callback table is much smaller than earlier generations.
- Risks/study notes: visible implementation is incomplete for a full KFD backend, with no compute HQD load/destroy path here and stubs for clear-watch and SDMA doorbell query; wave launch mode specially treats mode `4` as `STALL_VMID`.
