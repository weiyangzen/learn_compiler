# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v12_1.c

Source group: `group-001319-f489da0b73c4`
Grouped report: `Docs/researches/groups/group-001319-f489da0b73c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v12_1.c`
- Purpose: GFX12.1/XCC-aware follow-on backend for dump, wave control, debug traps, and address-watch programming.
- Important symbols/configuration: instance-aware SRBM helpers, `init_interrupts_v12_1`, `get_sdma_rlc_reg_offset` using `num_inst_per_xcc`, `hqd_dump_v12_1`, `hqd_sdma_dump_v12_1`, `wave_control_execute_v12_1`, `kgd_gfx_v12_1_*debug*`, `kgd_gfx_v12_1_set_address_watch`, and `gfx_v12_1_kfd2kgd`.
- Dependencies/integration: uses `amdgpu_gfx_select_me_pipe_q`, `GET_INST`, per-XCC SDMA instance math, and GFX12.1 register definitions.
- Risks/study notes: still partial like `gfx_v12.c`; raw `kmalloc(HQD_N_REGS*2*sizeof(uint32_t))` is used instead of `kmalloc_objs`; watch-address high bits expand to `0x1ffffff`, which is a visible ABI/register-layout difference from v12’s 16-bit high field mask.
