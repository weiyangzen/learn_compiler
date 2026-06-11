# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v12.c

Source group: `group-001370-222100209a5e`
Grouped report: `Docs/researches/groups/group-001370-222100209a5e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v12.c`
- Purpose: GFX12.0-specific DQM hooks, still following the v10/v11 simplified model.
- Important symbols: `device_queue_manager_init_v12`, `set_cache_memory_policy_v12`, `compute_sh_mem_bases_64bit`, `init_sdma_vm_v12`.
- Dependencies/configuration: uses `gc_12_0_0_sh_mask.h` and `soc24_enum.h`.
- Integration role: slots into `device_queue_manager_init` when `KFD_GC_VERSION(dev) >= IP_VERSION(12, 0, 0)` but below v12.1.
- Risks: caller-provided cache-policy/aperture arguments are ignored here too; `update_qpd_v12` is a stub, so dynamic behavior is absent.
- Study notes: compare directly with v12.1; v12.1 is where visible per-process retry/XNACK handling starts to matter again.
