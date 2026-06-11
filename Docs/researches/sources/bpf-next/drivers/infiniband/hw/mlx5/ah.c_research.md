# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/ah.c

Source group: `group-001997-eb755accd2fe`
Grouped report: `Docs/researches/groups/group-001997-eb755accd2fe_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/ah.c`
Purpose: mlx5 address-handle creation/query logic, including RoCE-specific UDP source-port and DMAC programming.

- Important symbols: `mlx5_ib_create_ah()`, `mlx5_ib_query_ah()`, internal `create_ib_ah()`, `mlx5_ah_get_udp_sport()`.
- Configuration/details: RoCE AHs require GRH; userspace RoCE creation returns a response containing `dmac`; for RoCEv2 with flow label, UDP source port may be derived from flow label, otherwise device minimum is used.
- Dependencies: RDMA AH helpers (`rdma_ah_*`), GID type inspection, mlx5 RoCE helpers like `mlx5_get_roce_udp_sport_min()` and `mlx5r_ib_rate()`.
- Integration role: converts generic RDMA AH attributes into mlx5 AV fields used later by send/WQE logic and query paths.
- Risks: AH behavior depends on GID type and transport; RoCE and InfiniBand paths diverge in field meaning; query reconstructs only what is stored in the AV, not necessarily all original user intent.
- Study notes: watch the encoding of `grh_gid_fl`, `stat_rate_sl`, and RoCE-only fields (`rmac`, `udp_sport`, ECN bit in `tclass`).
