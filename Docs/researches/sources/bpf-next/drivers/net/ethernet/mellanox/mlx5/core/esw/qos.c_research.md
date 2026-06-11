# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/qos.c

Source group: `group-002564-2e47ac4f498d`
Grouped report: `Docs/researches/groups/group-002564-2e47ac4f498d_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/qos.c`
Purpose: implements eswitch QoS hierarchy and devlink-rate integration, including root/vports TSAR creation, leaf/node max/min rate control, TC arbitration, rate-limit elements, and parent-child hierarchy moves. Important symbols are the private `mlx5_qos_domain` and `mlx5_esw_sched_node`, `mlx5_esw_qos_set_vport_rate()`, devlink rate callbacks, normalization helpers that convert `min_rate` to firmware `bw_share`, and the substantial state-machine around `SCHED_NODE_TYPE_*`; dependencies include hardware QoS capability checks, scheduling-element commands, devlink rate API, RTNL for link-speed/LAG checks, and tracepoints. Integration role is the main bandwidth-control engine for eswitch ports and rate nodes; risks are high because hierarchy updates are multi-step and partially reversible, several modes share the same `vport->qos.sched_node`, unsupported TC counts/cross-eswitch parenting are runtime-validated, and correctness depends on subtle lock discipline between `state_lock` and the QoS domain mutex.
