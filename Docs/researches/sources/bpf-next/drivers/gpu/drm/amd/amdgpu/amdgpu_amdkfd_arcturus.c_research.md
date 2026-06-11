# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c

Source group: `group-001319-f489da0b73c4`
Grouped report: `Docs/researches/groups/group-001319-f489da0b73c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c`
- Purpose: Arcturus-specific backend pieces, especially SDMA HQD handling and debug-trap behavior that temporarily changes barrier semantics.
- Important symbols/configuration: `get_sdma_rlc_reg_offset`, `kgd_arcturus_hqd_sdma_load/dump/is_occupied/destroy`, `suspend_resume_compute_scheduler`, `set_barrier_auto_waitcnt`, `kgd_arcturus_enable_debug_trap`, `kgd_arcturus_disable_debug_trap`, and `arcturus_kfd2kgd`.
- Dependencies/integration: combines GFX9 shared compute helpers with Arcturus SDMA register layouts; coordinates with DRM scheduler, fence draining, KFD suspend/resume, and `SQ_CONFIG.DISABLE_BARRIER_WAITCNT`.
- Risks/study notes: debug enable/disable is invasive, taking `reset_domain->sem`, suspending KFD, stopping schedulers, waiting for idle, then mutating global SQ behavior; all SDMA ops use timeout polling and depend on `read_user_wptr` fallback behavior.
