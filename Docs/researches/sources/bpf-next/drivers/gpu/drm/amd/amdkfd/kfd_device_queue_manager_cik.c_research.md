# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_cik.c

Source group: `group-001370-222100209a5e`
Grouped report: `Docs/researches/groups/group-001370-222100209a5e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_cik.c`
- Purpose: CIK/GFX7-specific DQM hooks for cache/aperture programming and SDMA VM setup.
- Important symbols: `device_queue_manager_init_cik`, `set_cache_memory_policy_cik`, `compute_sh_mem_bases_64bit`, `init_sdma_vm`.
- Dependencies/configuration: uses older register masks from `cik_regs.h`, `oss_2_4_sh_mask.h`, and `gfx_7_2_sh_mask.h`. APE1 programming is validated against `APE1_FIXED_BITS_MASK` and `APE1_LIMIT_ALIGNMENT`.
- Integration role: populates `asic_ops` so generic DQM code can program per-process SH_MEM state correctly on CIK hardware.
- Risks: APE1 support is strict and rejects ranges that do not match hardware encoding rules. `update_qpd_cik` is a no-op, so any future per-process dynamic policy for this generation must be added elsewhere.
- Study notes: compare with `vi` to see how the same concept evolved. This file still carries the “64-bit user aperture encoded by top nybble” model.
