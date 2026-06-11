# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v7.c

Source group: `group-001319-f489da0b73c4`
Grouped report: `Docs/researches/groups/group-001319-f489da0b73c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v7.c`
- Purpose: legacy CIK/GFX7 KFD backend for SH memory, queue load/dump/destroy, SDMA queue control, VMID/PASID mapping, scratch backing, and VM fault support.
- Important symbols/configuration: SRBM helpers, `kgd_program_sh_mem_settings`, `kgd_set_pasid_vmid_mapping`, `kgd_hqd_load`, `kgd_hqd_sdma_load`, `kgd_hqd_destroy`, `kgd_wave_control_execute`, `set_scratch_backing_va`, `set_vm_context_page_table_base`, `read_vmid_from_vmfault_reg`, and `gfx_v7_kfd2kgd`.
- Dependencies/integration: relies on raw CIK/GMC/OSS register headers and `cik_mqd` / `cik_sdma_rlc_registers`; `read_user_wptr` is used with an explicit drop/reacquire of `srbm_mutex` to avoid lock inversion.
- Risks/study notes: dequeue destroy uses busy waiting with IRQs disabled and preemption off; page-table programming only writes the low 32-bit VM base register visible here; `kgd_hqd_sdma_get_doorbell` is an unimplemented stub.
