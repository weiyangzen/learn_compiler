# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v10_3.c

Source group: `group-001319-f489da0b73c4`
Grouped report: `Docs/researches/groups/group-001319-f489da0b73c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v10_3.c`
- Purpose: GFX10.3 variant backend with its own queue/SDMA register plumbing, VMID/PASID setup, and trap-handler programming while reusing GFX10 debug helpers.
- Important symbols/configuration: `set_pasid_vmid_mapping_v10_3`, `hqd_load_v10_3`, `hiq_mqd_load_v10_3`, `hqd_sdma_*_v10_3`, `hqd_destroy_v10_3`, `wave_control_execute_v10_3`, `program_trap_handler_settings_v10_3`, and `gfx_v10_3_kfd2kgd`.
- Dependencies/integration: uses `nv_grbm_select`, `v10_structs`, `OSSSYS`/`ATHUB` 2.1.0 register maps, KIQ queue mapping packets, and shared `kgd_gfx_v10_*` debug/address-watch helpers.
- Risks/study notes: comment says ATC is defeatured, yet `get_atc_vmid_pasid_mapping_info_v10_3` still reads ATC mapping state; PT-base setup lacks the visible VMID validity check present in v10/v9; queue WPTR logic retains the same “assume no overflow” heuristic.
