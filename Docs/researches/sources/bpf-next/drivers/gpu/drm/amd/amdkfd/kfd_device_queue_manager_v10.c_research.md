# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v10.c

Source group: `group-001370-222100209a5e`
Grouped report: `Docs/researches/groups/group-001370-222100209a5e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v10.c`
- Purpose: GFX10/Navi-specific DQM hooks.
- Important symbols: `device_queue_manager_init_v10`, `set_cache_memory_policy_v10`, `compute_sh_mem_bases_64bit`, `init_sdma_vm_v10`.
- Dependencies/configuration: uses `gc_10_1_0_*` register definitions and `navi10_enum.h`.
- Integration role: keeps generic DQM code generation-agnostic by supplying v10-specific SH_MEM base encoding and declaring that SDMAv4 no longer needs explicit virtual-address programming.
- Risks: `set_cache_memory_policy_v10` ignores the caller’s `default_policy`, `alternate_policy`, and aperture arguments; visible policy is effectively fixed. `update_qpd_v10` is a stub.
- Study notes: this is the first of several nearly identical “newer generation” files. The main distinction from older gens is that SH_MEM setup is much simpler and APE1 is disabled.
