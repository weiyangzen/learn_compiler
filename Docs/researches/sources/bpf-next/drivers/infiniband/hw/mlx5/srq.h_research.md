# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/srq.h

Source group: `group-002001-a1926a7ecc1c`
Grouped report: `Docs/researches/groups/group-002001-a1926a7ecc1c_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/srq.h`
- Purpose: SRQ core types and command interface shared by SRQ implementation files.
- Important symbols/configuration: SRQ flags (`MLX5_SRQ_FLAG_ERR`, `MLX5_SRQ_FLAG_WQ_SIG`, `MLX5_SRQ_FLAG_RNDV`), `struct mlx5_srq_attr` command payload description, `struct mlx5_core_srq` tracked SRQ resource with event callback and common refcount header, `struct mlx5_srq_table` notifier/xarray storage, and command prototypes (`mlx5_cmd_create_srq`, `mlx5_cmd_destroy_srq`, `mlx5_cmd_query_srq`, `mlx5_cmd_arm_srq`, `mlx5_cmd_get_srq`).
- Dependencies: `mlx5_ib.h`, ib_umem, common resource infrastructure.
- Integration role: shared contract between verbs-facing SRQ code and firmware-command backend.
- Risks: `mlx5_srq_attr` mixes software-only and firmware-derived fields; callers must initialize the right subset for each SRQ type.
- Study notes: the `common` member being first in `mlx5_core_srq` mirrors the QP resource-tracking pattern.
