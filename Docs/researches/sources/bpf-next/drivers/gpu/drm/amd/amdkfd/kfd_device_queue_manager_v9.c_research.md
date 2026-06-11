# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v9.c

Source group: `group-001370-222100209a5e`
Grouped report: `Docs/researches/groups/group-001370-222100209a5e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v9.c`
- Purpose: GFX9-specific DQM hooks, including support for `noretry`, F8 mode on 9.4.3/9.4.4, and optional MFMA precision mode on 9.5.0.
- Important symbols: `device_queue_manager_init_v9`, `set_cache_memory_policy_v9`, `update_qpd_v9`, `compute_sh_mem_bases_64bit`, `init_sdma_vm_v9`.
- Dependencies/configuration: uses `gc_9_4_3_sh_mask.h` and `vega10_enum.h`; consults `KFD_SUPPORT_XNACK_PER_PROCESS`, `kfd->noretry`, and `misc_process_properties`.
- Integration role: this is the main “modern but pre-v12.1” hook where SH_MEM config may be rebuilt per process based on retry/XNACK and precision flags.
- Risks: `set_cache_memory_policy_v9` and `update_qpd_v9` both mutate `sh_mem_config`; callers need to understand when cached values are reused versus initialized from zero. Policy inputs for cache behavior are still ignored despite the function name.
- Study notes: this file pairs closely with `kfd_flat_memory.c` because both change behavior at the v9 boundary.
