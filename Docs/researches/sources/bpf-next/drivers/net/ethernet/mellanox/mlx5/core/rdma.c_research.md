# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/rdma.c

Source group: `group-002570-1b4b4386c932`
Grouped report: `Docs/researches/groups/group-002570-1b4b4386c932_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/rdma.c`
Purpose: enables/disables RoCE exposure for mlx5 in eswitch contexts by programming a minimal RDMA RX flow table and default GID.

Important symbols/configuration: `mlx5_rdma_enable_roce_steering()` creates a 1-entry RDMA RX flow table/group and an allow rule pinned to manager vport traffic; `mlx5_rdma_make_default_gid()` synthesizes a link-local IPv6 GID from the NIC MAC; enable/disable sequences pair NIC vport RoCE state with GID programming and steering setup.

Dependencies/integration: depends on eswitch helpers, flow-table APIs, `mlx5_core_roce_gid_set()`, NIC vport RoCE enable/disable calls, and RDMA namespaces.

Risks: cleanup ordering matters; enable path carefully unwinds on later failure; feature is gated on `MLX5_CAP_GEN(dev, roce)` and RDMA flow-table capabilities.

Study notes: this code is not generic RDMA bring-up; it specifically handles RoCE plumbing inside mlx5 core when eswitch support is compiled in.
