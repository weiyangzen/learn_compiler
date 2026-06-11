# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/mlx5_ib.h

Source group: `group-001999-3fa5c9df49cd`
Grouped report: `Docs/researches/groups/group-001999-3fa5c9df49cd_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/mlx5_ib.h`
- Purpose: central private header for mlx5 IB/RDMA, defining the driver’s private object model, feature flags, stage/profile machinery, helper macros, and cross-file prototypes.
- Important symbols: core structs `mlx5_ib_dev`, `mlx5_ib_qp`, `mlx5_ib_cq`, `mlx5_ib_srq`, `mlx5_ib_mr`, `mlx5_ib_ucontext`, `mlx5_ib_port`, `mlx5_ib_resources`; GSI support types; mmap command/type enums; staged init enums `MLX5_IB_STAGE_*`; profile descriptors `struct mlx5_ib_profile`.
- Configuration/ABI relevance: many inline helpers encode user/kernel ABI behavior, including CQ flag validation, user index validation, UAR-per-page logic, ODP stubs under `CONFIG_INFINIBAND_ON_DEMAND_PAGING`, MACsec stubs via `macsec.h`, and representor/raw-eth exposure through included headers.
- Dependencies/integration: this header ties together `srq.h`, `qp.h`, `macsec.h`, RDMA core headers, and mlx5 core headers. Most `.c` files in this subset use it as the shared state contract.
- Risks: structure layout is extensive and highly shared; changes ripple across many translation units and user-visible behavior. Several inline helpers bake in assumptions about capabilities, page sizes, and LAG behavior, so subtle header edits can cause broad regressions.
- Study notes: for repository study, this is the map of the subsystem. Read `mlx5_ib_dev`, `mlx5_ib_qp`, `mlx5_ib_gsi_qp`, `mlx5_ib_port`, and the stage/profile enums first, then map each `.c` file back to the fields and prototypes it owns.
