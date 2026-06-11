# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/restrack.c

Source group: `group-002001-a1926a7ecc1c`
Grouped report: `Docs/researches/groups/group-002001-a1926a7ecc1c_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/restrack.c`
- Purpose: RDMA restrack integration for mlx5, exposing raw firmware dumps and mlx5-specific metadata/statistics through netlink.
- Important symbols/configuration: `dump_rsc()` iterates `mlx5_rsc_dump_next()` into a bounded `MAX_DUMP_SIZE` buffer. `fill_res_*_raw()` export raw CQ/MR/QP PRM dumps. `fill_res_mr_entry()` and `fill_stat_mr_entry()` add ODP-specific metadata and counters. `fill_res_qp_entry()` labels driver QP subtypes like `REG_UMR`, `DCT`, and `DCI`. `restrack_ops` is installed by `mlx5_ib_restrack_init()`.
- Dependencies: RDMA restrack/netlink helpers, mlx5 resource dump API, and mlx5 IB type conversions (`to_mmr`, `to_mqp`, `to_mcq`).
- Integration role: diagnostic/observability layer only; no control-path logic, but it exposes internal resource state to tooling.
- Risks: raw dump size is capped at 1024 bytes; larger firmware dump sequences fail. ODP stats/reporting only applies when access flags indicate ODP.
- Study notes: useful when correlating driver-visible objects with firmware raw dumps during debugging.
