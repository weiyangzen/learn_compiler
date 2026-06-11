# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/dm.h

Source group: `group-001998-a3a7b5ff4adf`
Grouped report: `Docs/researches/groups/group-001998-a3a7b5ff4adf_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/dm.h`
- Purpose: header for mlx5 device-memory objects and helpers.
- Important symbols: `struct mlx5_ib_dm` is the common base (`ib_dm`, type, device address, size); `struct mlx5_ib_dm_memic` adds mmap entry, op xarray, mutex, refcount, requested length; `struct mlx5_ib_dm_icm` adds `obj_id`; inline `to_mdm()/to_memic()/to_icm()` cast helpers.
- Dependencies/config: includes `mlx5_ib.h`; exports `mlx5_ib_dev_dm_ops`, `mlx5_ib_dm_defs`, allocation/mmap-free helpers, and MEMIC deallocation helpers.
- Integration role: shared layout contract between verbs hooks, mmap cleanup, and DM allocation logic.
- Risks: MEMIC and ICM share the same base but have different teardown rules; callers must branch on `type`.
- Study notes: `req_length` preserves original user length separately from rounded hardware allocation size.
