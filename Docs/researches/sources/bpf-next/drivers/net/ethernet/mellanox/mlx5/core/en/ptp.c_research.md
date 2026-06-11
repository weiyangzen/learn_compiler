# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/ptp.c

Source group: `group-002555-ed0446b00080`
Grouped report: `Docs/researches/groups/group-002555-ed0446b00080_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/ptp.c`
- Builds the dedicated PTP channel: optional RX RQ plus per-TC TX SQs and separate timestamp CQ. It also manages RX flow steering for L2/UDP PTP, NAPI polling, metadata tracking for TX port-timestamp CQEs, and recovery when CQE/port timestamps diverge too much or become unhealthy.
- Important structures are `mlx5e_ptp_fs`, `mlx5e_ptp_params`, metadata freelist/map, and the pending-port-CQE tracker list. Dependencies span queue builders from `params.c`, flow steering redirect helpers, timestamp translators, health reporter hooks, and netdev/NAPI APIs. Risks: complex dual-timestamp matching, metadata-capacity coupling to SQ size and capability `ts_cqe_metadata_size2wqe_counter`, and recovery paths triggered by time-difference or undelivered-CQE heuristics.
