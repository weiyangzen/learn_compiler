# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/nv_param.c

Source group: `group-002569-0b77d15b618b`
Grouped report: `Docs/researches/groups/group-002569-0b77d15b618b_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/nv_param.c`
- Purpose: exposes selected non-volatile device configuration items through devlink params by reading/writing the `MNVDA` register format.
- Key symbols: many register layout structs (`mlx5_ifc_*_bits`), helpers `mlx5_nv_param_read/write`, devlink param handlers for `ENABLE_SRIOV`, `TOTAL_VFS`, `cqe_compress_type`, `swp_l4_csum_mode`, and register helpers like `mlx5_nv_param_read_sw_offload_conf`.
- Dependencies/integration: depends on `mlx5_core_access_reg`, `devlink` param framework, `MLX5_REG_MNVDA`, and PF-only registration via `mlx5_nv_param_register_dl_params`.
- Configuration/details: supports access modes `NEXT/CURRENT/DEFAULT`; string enums are hard-coded (`balanced/aggressive`, `default/full_csum/l4_only`); SR-IOV handling distinguishes global vs per-PF NVRAM controls.
- Risks: code mutates shared `mnvda` buffers and sometimes reuses `data` pointers across `memset()`/re-read boundaries; correctness depends on `MLX5_ADDR_OF` recalculation discipline. `TOTAL_VFS` validate uses `val.vu16` while set/get use `vu32`, which is worth checking. Writes are permanent devlink params, so mistakes are persistent.
- Study notes: the main pattern is read current NV blob, patch a field in `configuration_item_data`, then write the whole blob back; capability reads gate user-visible validation.
