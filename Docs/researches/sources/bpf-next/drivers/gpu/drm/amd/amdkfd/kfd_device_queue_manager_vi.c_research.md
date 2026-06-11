# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_vi.c

Source group: `group-001370-222100209a5e`
Grouped report: `Docs/researches/groups/group-001370-222100209a5e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_vi.c`
- Purpose: VI/GFX8-specific DQM hooks, structurally similar to CIK but with updated register encodings and cache policy values.
- Important symbols: `device_queue_manager_init_vi`, `set_cache_memory_policy_vi`, `compute_sh_mem_bases_64bit`, `init_sdma_vm`.
- Dependencies/configuration: uses `gfx_8_0_*` and `oss_3_0_sh_mask.h`; validates APE1 against the same alignment/fixed-bit constraints as CIK.
- Integration role: supplies `asic_ops` for Carrizo/Tonga/Fiji/Polaris/VegaM generation devices selected by the generic DQM constructor.
- Risks: fixed 64-bit aperture assumptions remain, and `update_qpd_vi` is a stub. Incorrect APE1 base/limit inputs are rejected rather than partially sanitized.
- Study notes: compare with CIK to see cache MTYPE differences (`MTYPE_UC/NC` here vs `MTYPE_NONCACHED/CACHED` there).
