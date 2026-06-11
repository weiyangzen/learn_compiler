# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/ipsec_fs_roce.c

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/ipsec_fs_roce.c`
- Purpose: builds NIC/RDMA flow tables for RoCE-over-UDP traffic to interact with IPsec, including special MPV slave/master aliasing flows for multi-function setups.
- Key symbols: `struct mlx5_ipsec_rx_roce` and `mlx5_ipsec_tx_roce` hold FT/group/rule state plus alias IDs/keys; `ipsec_fs_roce_setup_udp_dport()` matches `ROCE_V2_UDP_DPORT`; RX creation (`mlx5_ipsec_fs_roce_rx_create()`) makes a NIC table with RoCE-hit and miss groups, then either a local RDMA FT or MPV alias path via `ipsec_fs_roce_rx_mpv_create()`, and installs RoCE-hit/miss rules through `ipsec_fs_roce_rx_rule_setup()`; TX creation mirrors this, either local or alias-based through `ipsec_fs_roce_tx_mpv_create()`; aliasing uses `mlx5_cmd_allow_other_vhca_access()` plus `mlx5_cmd_alias_obj_create()`.
- Dependencies/integration/risks: depends on RDMA and NIC IPsec namespaces, devcom peer discovery, MPV role checks, cross-VHCA flow-table alias capabilities, and random access keys. This is one of the most failure-prone pieces in the set: many objects span two devices, rollback crosses ownership boundaries, and event-driven recreate paths (`from_event`) must preserve alias keys.
