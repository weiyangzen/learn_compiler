# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v10.c

Source group: `group-001319-f489da0b73c4`
Grouped report: `Docs/researches/groups/group-001319-f489da0b73c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v10.c`
- Purpose: main GFX10 KFD backend covering queue programming, SDMA queue management, VMID/PASID mapping, debug traps, address watch, and trap-handler setup.
- Important symbols/configuration: SRBM helpers, `kgd_program_sh_mem_settings`, `kgd_set_pasid_vmid_mapping`, `kgd_hqd_load`, `kgd_hiq_mqd_load`, `kgd_hqd_sdma_*`, `kgd_hqd_destroy`, `kgd_gfx_v10_*debug*`, `kgd_gfx_v10_set_address_watch`, `program_trap_handler_settings`, and `gfx_v10_kfd2kgd`.
- Dependencies/integration: depends on `nv_grbm_select`, KIQ packet programming, GFX hub VM setup, ATHUB/OSSSYS register maps, and shared KFD debug-trap ioctl masks.
- Risks/study notes: PASID mapping completion wait is compiled out with `#if 0`; several callback slots are visible stubs (`hqd_get_pq_addr`, `hqd_reset`, `hqd_sdma_get_doorbell`); debug-trap override is intentionally restricted to address-watch because the trap mask is global, not per-process.
