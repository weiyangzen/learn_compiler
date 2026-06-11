# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v11.c

Source group: `group-001319-f489da0b73c4`
Grouped report: `Docs/researches/groups/group-001319-f489da0b73c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v11.c`
- Purpose: GFX11 backend with soc21 register selection, updated SDMA queue register layout, and per-VMID trap-control image builders.
- Important symbols/configuration: `program_sh_mem_settings_v11`, `set_pasid_vmid_mapping_v11`, `hqd_load_v11`, `hiq_mqd_load_v11`, `hqd_sdma_*_v11`, `hqd_destroy_v11`, `kgd_gfx_v11_*debug*`, trap-mask conversion helpers, `kgd_gfx_v11_set_address_watch`, and `gfx_v11_kfd2kgd`.
- Dependencies/integration: uses `soc21_grbm_select`, GFX11 register names (`reg*`), KIQ mapping packets, and shared VM setup via `gfxhub.funcs->setup_vm_pt_regs`.
- Risks/study notes: `get_atc_vmid_pasid_mapping_info` is explicitly `NULL`; multiple helpers remain stubbed (`clear_address_watch`, `hqd_get_pq_addr`, `hqd_reset`, `hqd_sdma_get_doorbell`); wave-start/end trap support is conditioned on `amdgpu_ip_version(...) >= 11.0.4`.
