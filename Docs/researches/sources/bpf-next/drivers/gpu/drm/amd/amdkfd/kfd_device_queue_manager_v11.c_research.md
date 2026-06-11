# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v11.c

Source group: `group-001370-222100209a5e`
Grouped report: `Docs/researches/groups/group-001370-222100209a5e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v11.c`
- Purpose: GFX11-specific DQM hook registration, nearly identical in structure to v10.
- Important symbols: `device_queue_manager_init_v11`, `set_cache_memory_policy_v11`, `compute_sh_mem_bases_64bit`, `init_sdma_vm_v11`.
- Dependencies/configuration: uses `gc_11_0_0_*` masks and `soc21_enum.h`.
- Integration role: provides v11 `asic_ops` so the common DQM can initialize MQD managers and SH_MEM configuration without special-casing the generation in the main file.
- Risks: same as v10, policy inputs are ignored and `update_qpd_v11` is a stub. Any v11 per-process behavior beyond fixed SH_MEM defaults must come from other code.
- Study notes: useful mainly as a generation selector and for confirming that SDMA VM address programming remains unnecessary on SDMAv4+.
