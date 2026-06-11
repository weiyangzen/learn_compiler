# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_arfs.c

Source group: `group-002559-6bc5f062f569`
Grouped report: `Docs/researches/groups/group-002559-6bc5f062f569_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_arfs.c`
- Purpose: accelerated RFS implementation for mlx5e. It creates per-protocol flow tables, manages per-flow steering rules, and redirects matching flows to chosen RX queues based on `ndo_rx_flow_steer`.
- Important symbols:
  - State:
    - `struct mlx5e_arfs_tables`: four protocol tables, hash buckets, workqueue, enable bit.
    - `struct arfs_rule`: flow key tuple, current RXQ, filter id, work item, installed rule.
  - Table lifecycle: `mlx5e_arfs_create_tables()`, `mlx5e_arfs_destroy_tables()`, `mlx5e_arfs_enable()`, `mlx5e_arfs_disable()`.
  - Rule lifecycle: `arfs_alloc_rule()`, `arfs_add_rule()`, `arfs_modify_rule_rq()`, `arfs_may_expire_flow()`, `arfs_del_rules()`.
  - Fast entrypoint: `mlx5e_rx_flow_steer()`.
- Dependencies:
  - mlx5 TTC/flow-steering APIs.
  - Linux RPS/aRFS (`rps_may_expire_flow`, `skb_flow_dissect_flow_keys`).
  - mlx5e RX resource lookup for TIR numbers.
- Integration role: plugs into `ndo_rx_flow_steer` semantics and steers selected TCP/UDP IPv4/IPv6 flows to direct TIRs while default traffic still lands on TTC/RSS destinations.
- Risks:
  - Hash bucket selection uses only ports, so different IP tuples with same ports collide into the same hlist and rely on tuple compare.
  - Workqueue-based install/modify means the returned filter id can precede hardware rule installation.
  - State transitions depend on `MLX5E_ARFS_STATE_ENABLED`; callers during disable get `-EPERM`.
- Study notes:
  - Each aRFS table has a catch-all default rule that forwards back to the normal TIR for that traffic type.
  - Expiration is quota-limited (`MLX5E_ARFS_EXPIRY_QUOTA`) to amortize cleanup cost.
