# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v9.c

Source group: `group-001319-f489da0b73c4`
Grouped report: `Docs/researches/groups/group-001319-f489da0b73c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v9.c`
- Purpose: core GFX9 backend and shared library for later variants, implementing queue control, SDMA handling, debug traps, occupancy accounting, trap handler programming, queue reset, and VM/PT mapping.
- Important symbols/configuration: exported helpers `kgd_gfx_v9_acquire_queue/release_queue/get_queue_mask`, HQD/HIQ load/dump/destroy paths, `kgd_gfx_v9_set_pasid_vmid_mapping`, `kgd_gfx_v9_set_wave_launch_stall`, `kgd_gfx_v9_*debug*`, `kgd_gfx_v9_get_cu_occupancy`, `kgd_gfx_v9_hqd_get_pq_addr`, `kgd_gfx_v9_hqd_reset`, and `gfx_v9_kfd2kgd`.
- Dependencies/integration: feeds Arcturus/Aldebaran/GC 9.4.3 backends; touches both `mmhub` and `gfxhub` PT programming, uses RLC safe mode for queue reset, and scans `SPI_CSQ_WF_ACTIVE_STATUS` to estimate CU occupancy.
- Risks/study notes: trap override is deliberately restricted to address-watch OR because trap state is global; occupancy comments explicitly admit VMID/PASID remap races can skew counts; SDMA doorbell query is still stubbed even though queue reset and PQ-address recovery are implemented.
