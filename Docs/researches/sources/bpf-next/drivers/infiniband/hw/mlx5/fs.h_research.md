# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/fs.h

Source group: `group-001998-a3a7b5ff4adf`
Grouped report: `Docs/researches/groups/group-001998-a3a7b5ff4adf_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/fs.h`
- Purpose: flow-steering header with init and cleanup entry points.
- Important symbols: `mlx5_ib_fs_init()` allocates and initializes `flow_db`; inline `mlx5_ib_fs_cleanup()` frees transport-priority arrays and flow DB after `mlx5_ib_fs_cleanup_anchor()`.
- Dependencies/config: includes `mlx5_ib.h`; cleanup comments document special steering-anchor lifetime behavior.
- Integration role: small lifecycle wrapper around the much larger `fs.c` implementation.
- Risks: cleanup assumes anchor resources must survive ordinary anchor object destruction and are only fully removed when the RDMA device is torn down.
- Study notes: the inline cleanup comment is important for understanding why anchor-related tables are not destroyed during normal user object teardown.
