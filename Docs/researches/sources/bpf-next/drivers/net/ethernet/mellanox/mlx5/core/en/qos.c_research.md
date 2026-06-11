# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/qos.c

Source group: `group-002555-ed0446b00080`
Grouped report: `Docs/researches/groups/group-002555-ed0446b00080_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/qos.c`
- Bridges HTB/MQPRIO policy to actual mlx5e QoS SQ lifecycle. It validates rates, maps QoS qids into netdev TX queue indices, allocates/open/activates/deactivates/closes per-channel QoS SQ arrays, resets qdiscs during queue moves, and dispatches TC HTB commands to `htb.c`.
- Also contains a simpler MQPRIO rate-limit tree helper (`mlx5e_mqprio_rl_*`) that creates one root and `num_tc` leaf nodes in firmware. Dependencies include `params.c` builders, `htb.h`, firmware QoS node APIs, RCU queue pointers, and net/sched APIs. Risks: TXQ↔SQ pointer publication barriers matter for datapath correctness, queue-count assumptions differ when PTP is enabled, and failures opening SQs are sometimes tolerated while leaving class state partially present.
