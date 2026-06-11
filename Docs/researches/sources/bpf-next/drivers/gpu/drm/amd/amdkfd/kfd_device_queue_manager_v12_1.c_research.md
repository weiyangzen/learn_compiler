# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v12_1.c

Source group: `group-001370-222100209a5e`
Grouped report: `Docs/researches/groups/group-001370-222100209a5e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v12_1.c`
- Purpose: GFX12.1-specific DQM hooks with nontrivial per-process SH_MEM/VM-context programming.
- Important symbols: `device_queue_manager_init_v12_1`, `update_qpd_v12_1`, `compute_sh_mem_bases_64bit`, `init_sdma_vm_v12_1`.
- Dependencies/configuration: uses `gc_12_1_0_sh_mask.h`, `soc_v1_0_enum.h`, and directly reads `adev->vmhub[AMDGPU_GFXHUB(0)].vm_cntx_cntl`.
- Integration role: this is the first per-generation hook here that materially updates `qpd` on every process registration/update, including `vm_cntx_cntl`, F8 mode, and per-process XNACK/retry policy.
- Risks: unlike v10-v12, this file does not register `set_cache_memory_policy`, so the generic `set_cache_memory_policy` path will effectively no-op for v12.1 except via `update_qpd_v12_1`. The private aperture encoding changes to `scratch_base >> 58`, so misreading older-generation assumptions would be incorrect.
- Study notes: this file is the best place to study how KFD starts coupling SH_MEM setup with per-process retry permission on newer hardware.
