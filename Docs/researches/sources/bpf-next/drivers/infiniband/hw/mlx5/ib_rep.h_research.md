# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/ib_rep.h

Source group: `group-001999-3fa5c9df49cd`
Grouped report: `Docs/researches/groups/group-001999-3fa5c9df49cd_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/ib_rep.h`
- Purpose: small compile-time façade for representor support.
- Important symbols/configuration: exposes `raw_eth_profile`, `mlx5r_rep_init/cleanup()`, `create_flow_rule_vport_sq()`, and `mlx5_ib_get_rep_netdev()`. All are compiled to no-op/`NULL` stubs when `CONFIG_MLX5_ESWITCH` is disabled.
- Dependencies/integration: included by `main.c` and `ib_rep.c`; controls whether representor code participates in driver init and SQ steering.
- Risks: callers must tolerate `NULL`/stub behavior in non-eswitch builds; the header enforces that by returning safe defaults rather than `#ifdef`-splitting callers.
- Study notes: useful as the feature boundary for RDMA representor support.
